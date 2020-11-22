This is a proposal for Websocket-based payment tracking.

It seeks to handle most of the intricacies of tracking payments for common use-cases through a simple Websocket API,
where currently a mix of block confirmation callbacks and RPC calls are used.

## Payment tracking policies

Two policies are supported:

1. Single-use accounts. This is where a system picks a unique account and awaits sufficient total balance. Partial payment notifications are supported.

2. Block hand-off. In this case, a wallet signs a send block and hands it over to a payment processor, perhaps
through a QR code/callback address, or NFC. If the amount and destination account are correct, the block is handed
to the Websocket, which publishes it to the network. Once the block is confirmed, the payment notification is sent. This idea is explained in https://forum.nano.org/t/new-state-block-design/892/17

In both cases, the API is a Websocket subscription which then awaits the payment notification.

**Multiple such subscriptions can be in flight at the same time, and mixing policies are allowed.**

## Rationale

Reliably getting confirmed payment notifications is currently somewhat involving:

1. Subscribe to block confirmation or use http callback.
2. Periodically check pending in case the notification is missed (network issues, node or client crashes, etc)
3. For each pending entry, make sure the source block is confirmed.
4. In the case of partial payments, by mistake or intentional, multiple pending entries may exist.
5. If some or all of the funds are (auto) received, the account balance must be included, and only the confirmation height frontier balance can be trusted.
6. The source block may be pruned, so checking this will be another step.

The proposal collapses these steps into a Websocket subscription.

## Example

The nodejs script below connects to the local node and immediately starts tracking an account. While the example tracks only one account, any number of accounts can be tracked simultaneously.

Once at least 14 Nano are confirmed sent to the tracked account, a notification is sent to the Websocket client. This will automatically remove the tracking from the node. The tracking is also automatically removed if the timeout is reached before sufficient funds have been sent. A real system might use a timer and retry a few times - the node handles subscribing to the same account multiple times.

```js
const WS = require('ws');
const ReconnectingWebSocket = require('reconnecting-websocket');

// Create a WebSocket connection. If the node has not started yet, or it
// restarts/crashes, this will automatically reconnect.
const ws = new ReconnectingWebSocket('ws://[::1]:7078', [], {
	WebSocket: WS, connectionTimeout: 1000, maxRetries: 100000, 
	maxReconnectionDelay: 2000, minReconnectionDelay: 10
});

// Await payment for an hour. The timeout can be much shorter in most use-cases.
subscribe = (account, minimum_amount) => {
	const payment_subscription = {
		"action": "subscribe",
		"topic": "payment",
		"options": {
			"track": "account",
			"account": account,
			"minimum_amount": minimum_amount,
			"timeout_seconds": "3600"
		}
	}
	ws.send(JSON.stringify(payment_subscription));
}

// As soon as we connect, subscribe to payment
ws.onopen = () => {
	subscribe("nano_1kudxpn1pefzd3tfrdtuojrausdpm8sifxhhz3brsamjpnemdbgoz9ssoe8t", 
              "14000000000000000000000000000000");
};

// Payment notifications
ws.onmessage = msg => {
	console.log(msg.data);

	let notification = JSON.parse(msg.data);
	if (notification.topic === "payment") {
		console.log(notification.message.account, ' received ', notification.message.total_balance)
	}
};
```

## Subscription and notification formats

### Account policy

##### Subscription

```js
{
    "action": "subscribe",
    "topic": "payment",
    "options": {
        "track": "account",
        "account": "nano_1kudxpn1pefzd3tfrdtuojrausdpm8sifxhhz3brsamjpnemdbgoz9ssoe8t",
        "minimum_amount": "14000000000000000000000000000000",
        "timeout_seconds": "3600"
}
```

##### Notification

```js
{
    "topic": "payment",
    "time": "1603322788918",
    "message": {
        "account": "nano_1kudxpn1pefzd3tfrdtuojrausdpm8sifxhhz3brsamjpnemdbgoz9ssoe8t",
        "balance": "0",
        "pending": "14000000000000000000000000000000",
        "total_balance": "14000000000000000000000000000000"
    }
}
```

If funds have been received through a receive state block (automatically or manually), the field `balance` will be populated and confirmation height and hash will be available:

```js
{
    "topic": "payment",
    "time": "1603322788918",
    "message": {
        "account": "nano_1kudxpn1pefzd3tfrdtuojrausdpm8sifxhhz3brsamjpnemdbgoz9ssoe8t",
        "confirmed_frontier_hash": "51C1C6772704FFEDBBCAFD3355EE00B515E03272404E69BFA01ADFAB3641ED7E",
        "confirmed_height": "1",        
        "balance": "89000000000000000000000000000000",
        "pending": "10000000000000000000000000000000",
        "total_balance": "99000000000000000000000000000000"
    }
}
```

All amounts are in raw. Note that `total_balance` is simply the sum of `balance` and `pending`. *In most cases, `total_balance` is the field an external system should use, as it doesn't matter if the funds are pending or received: confirmed sends are irreversible.*

##### Partial payment response

If payments below the minimum amount are made, messages with topic `partial_payment` will be sent. The topic name is different to help prevent confusion in external systems, such as recording the partial amount as a full payment. The content of the message is otherwise exactly the same as regular `payment` topic messages. The external system may choose to ignore these notifications.


### Block policy

##### Subscription

```js
{
    "action": "subscribe",
    "topic": "payment",
    "id": "abc123",
    "options": {
        "track": "block",
        "timeout_seconds": "3600",
        "watch_work": true,
        "block": {
            "type": "state",
            "account": "xrb_1ng3rsukg39zxpxwozbmcqq13faow1s96i4gf8zt18pzoeu65udytkmfwsjf",
            "previous": "32B2CEA3AC383C57D176756D410971E25FE55516E86BDA92EF472665661E82E0",
            "representative": "xrb_1ng3rsukg39zxpxwozbmcqq13faow1s96i4gf8zt18pzoeu65udytkmfwsjf",
            "balance": "89000000000000000000000000000000",
            "link": "C89C847E4D2E5E20A8AA4D7D6CB04D037C70F59754A1D899ABCE5521843BE2E4",
            "signature": "822C53448D316677A4144D5ED3DF8770C185865788D958B8F242AD3FF19D7541822C53448D316677A4144D5ED3DF8770C185865788D958B8F242AD3FF19D7541",
            "work": "2d12e424fcfdccda"
      }
  }
```

`watch_work` is optional and defaults to `false`. If `true`, the node will attempt to regenerate work to get priority.

##### Notification

```js
{
    "topic": "payment",
    "time": "1603538004776",
    "id": "abc123",
    "message": {
        "account": "nano_1kudxpn1pefzd3tfrdtuojrausdpm8sifxhhz3brsamjpnemdbgoz9ssoe8t",
        "tracked_block_hash": "4F1B8FDA9EC736B60EBE649BEA936B5B9801F1F7E8EEB3B7913B8E251AF1F81F",
        "confirmed_frontier_hash": "C89C847E4D2E5E20A8AA4D7D6CB04D037C70F59754A1D899ABCE5521843BE2E4",
        "confirmed_height": "1",
        "balance": "326000000000000000000000000",
        "pending": "275",
        "total_balance": "326000000000000000000000275"
    }
}
```

When the block policy is used, the notification also include the tracked block hash. Since it's possible that other transactions happens on the account, the balance, pending and total_balance may all differ from the ledger at the time when the original send block was created. It's up to the external system to do proper accounting (specifically, it should already know the amount and hash of the tracked block, which is what matters in this scenario)

**If creating the send block manually rather than receiving it from a wallet (a feature not yet supported by wallets), it is highly recommended that the block is created according to https://docs.nano.org/integration-guides/key-management/#send-transaction**

The `id` field is optional and can be used for any payment subscription to correlate both valid responses and error responses.

### Error response

An error message will be sent if the subscription is invalid. Verification includes minimum amount > 0, account format and non-zero timeouts.

Example:

```
{
    "ack": "subscribe",
    "time": "1603499072376",
    "error": "Invalid or missing block for block tracking",
    "error_code": "6"
}
```

The possible errors are as follows:

| Error code  | Description                                            | Applies to policy |
| ----------- | ------------------------------------------------------ |-------------------|
| 1           | Unknown payment tracking error                         | all               |
| 2           | Invalid or missing tracking policy                     | all               |
| 3           | Invalid or missing timeout                             | all               |
| 4           | Invalid or missing minimum amount for account tracking | account           |
| 5           | Invalid or missing account for account tracking        | account           |
| 6           | Invalid or missing block for block tracking            | block             |

## Handling timeouts

The node does not send a message when a payment tracking times out, it merely releases resources in the node associated with the tracking.

The reason for this is that the external system should set up a timer *anyway* to retry subscriptions, because any timeout notification could be missed. For instance, the node may
restart, there might be intermittent network issues, and so on.

## What if the node or external system is down at the time of payment?

In this case, payment notification will still happen once the external system reconnects and subscribes. Behind the scenes, the payment tracker
periodically checks confirmed balance and pending on tracked accounts. In the case of block tracking, block confirmation status is periodically checked.

## May I get multiple notifications?

A notification is sent only once per subscription. However, if an external system subscribes again with the same criteria, another 
notification will be sent if confirmed funds are still above the minimum (for the account policy) or the block is confirmed (for the block policy)

## Security considerations

Until wss:// [gets supported by the node](https://github.com/nanocurrency/nano-node/pull/3032), the external system endpoint should either be local or communicate with the node over a secured connection, such as using nginx as a reverse proxy to add wss capabilities. Without this, MITM attacks are conceivable. In most cases, the payment tracking "client" should be a properly secured payment processing server which in turn serve clients.

## Requirements

Design requirements:

- No missed payment notifications even if node or external system is down at the time of payment.
- Notification only on confirmed fund availability. That is, all sends (whether received or not) must
be confirmed.
- Allow multiple payments until minimum is reached. An interesting use-case is splitting a bill - the `payment` notification
is sent only when enough funds are sent, otherwise `partial_payment` is sent. Another use-case is if the user makes a mistake and sends insufficient funds - the user can send more funds later. Bill splitting can also be implemented with block hand-off by requesting payment multiple times; the PoS backend can do the necessary accounting to relate the payments if necessary (say, to produce a single receipt)
- External systems must be able to subscribe to the same payment account multiple times to retry/extend timeout.
- No persistent storage requirements in the node.
- No configuration beyond enabling Websockets.
- All amounts must be [raw](https://docs.nano.org/protocol-design/distribution-and-units/?h=+units#unit-dividers)
- All tracking actions should be logged.
- Support tracking both accounts that are auto-receiving and those that are not.
- Support pruning.

External system requirements:

- Rather than relying on complicated guaranteed-delivery message queuing,
the external system should simply keep subscribing to the payment until the minimum
amount is reached (within a timeout that makes sense for the system)
- When a notification is received, the external system should do proper accounting and ignore duplicate notifications (e.g. due to bugs in either system)
- The external system must not send funds from a tracked account until internal accounting of the payment is completed.
