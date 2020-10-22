This is a proposal for Websocket-based payment notifications. 

It seeks to handle all the intricacies of the common new-account-per-payment use-case. The message format and workflow should be general enough to support future payment tracking policies.

## Prototype
A working prototype is available here: https://github.com/cryptocode/raiblocks/commit/b0b3fee0bac9e2922bf8d6bdedeeb221c5dfab93.patch

Download the patch and run `git apply b0b3fee0bac9e2922bf8d6bdedeeb221c5dfab93.patch`, rebuild node or wallet, then run with Websockets enabled in config.

<sub>In case of merge conflicts as the prototype gets out of sync with node development, try checking out ccdbda748c7bc3c43e15da3e6a41243edbfd29be from the develop branch and apply the patch</sub>

## Rationale

Reliably getting confirmed payment notifications in Nano is currently somewhat involving:

1. Subscribe to block confirmation or use http callback.
2. Periodically check pending in case the notification is missed (network issues, node or client crashes, etc)
3. For each pending entry, make sure the source block is confirmed.
4. In the case of partial payments, by mistake or intentional, multiple pending entries may exists.
5. If some or all of the funds are (auto) received, the account balance must be checked, and only the confirmation height frontier balance can be trusted.
6. The source block may be pruned, so checking this will be another step if the source block is not found.

The payment subscription takes care of all these cases through a simple API.

## Sample

The example below connects to the local node and immediately starts tracking an account.

Once at least 5 raw are confirmed sent to the tracked account, a notification is sent to the Websocket client. This will automatically
remove the tracking from the node. The tracking is also automatically removed if the timeout is reached before sufficient funds
have been sent. A real system might use a timer and retry a few times - the node handles subscribing to the same account multiple times.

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
			"account": account,
			"minimum_amount": minimum_amount,
			"timeout_seconds": "3600"
		}
	}
	ws.send(JSON.stringify(payment_subscription));
}

// As soon as we connect, subscribe to payment
ws.onopen = () => {
	subscribe("nano_1kudxpn1pefzd3tfrdtuojrausdpm8sifxhhz3brsamjpnemdbgoz9ssoe8t", "5");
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

## Notification format

```
{
    "topic": "payment",
    "time": "1603322788918",
    "message": {
        "account": "nano_1kudxpn1pefzd3tfrdtuojrausdpm8sifxhhz3brsamjpnemdbgoz9ssoe8t",
        "balance": "0",
        "pending": "500",
        "total_balance": "500"
    }
}
```

All amounts are in raw.

Note that `total_balance` is simply the sum of `balance` and `pending`. 

**In most cases, `total_balance` is the field an external system should use, as it doesn't matter if the funds are pending or received (confirmed sends are irreversible)**

If funds have been received through a receive state block (automatically or manually), the field `balance` will be populated and confirmation height and hash will be available:

```
{
    "topic": "payment",
    "time": "1603322788918",
    "message": {
        "account": "nano_1kudxpn1pefzd3tfrdtuojrausdpm8sifxhhz3brsamjpnemdbgoz9ssoe8t",
        "confirmed_frontier_hash": "C9D8C4E05D4D05DD0885A147D38056D56B74B142FB00B661AFA6E481463813C6",
        "confirmed_height": "1",        
        "balance": "890000000000000000000000000",
        "pending": "500",
        "total_balance": "890000000000000000000000500"
    }
}
```


## Error response

An error message will be sent if the subscription is invalid. Verification includes minimum amount > 0, account format and non-zero timeouts.

Example where the account is ill-formed:

```
{
    "ack": "subscribe",
    "time": "1603367230511",
    "error": "Invalid tracking account"
}
```

## Handling timeouts

The node does not send a message when a payment tracking times out, it merely releases resources in the node associated with the tracking.

The reason for this is that the external system should set up a timer *anyway* because any timeout notification may be missed. For instance, the node may
restart, there might be intermittent network issues, and so on.

## What if the node or external system is down at the time of payment?

In this case, payment notification will still happen once the external system reconnects and subscribes. Behind the scenes, the payment tracker
periodically checks confirmed balance and pending on tracked accounts.

## May I get multiple notifications?

A notification is sent only once per subscription. However, if an external system subscribes again (on the same or another connection), another 
notification will be sent if confirmed funds are still above the minimum.

## Requirements

Design requirements:

- No missed payment notifications even if node or external system is down at the time of payment.
- Notification only on confirmed fund availability. That is, all sends (whether received or not) must
be confirmed.
- Allow multiple payments until minimum is reached. An interesting use-case is splitting a bill - the notification
is sent only when enough funds are sent. Another use-case is if the user makes a mistake and sends insufficient funds - the user can send more funds later.
- External systems must be able to subscribe to the same payment account multiple times to retry/extend timeout.
- No persistent storage requirements in the node.
- No configuration beyond enabling Websockets.
- Support per-payment accounts, but message format should allow for future tracking policies.
- All amounts are [raw](https://docs.nano.org/protocol-design/distribution-and-units/?h=+units#unit-dividers)
- All tracking actions should be logged.
- Support tracking both accounts that are auto-receiving and those that are not.
- Support pruning.

External system requirements:

- Rather than relying on complicated guaranteed-delivery message queuing,
the external system should simply keep subscribing to the payment until the minimum
amount is reached (within the timeout that makes sense for the system). 
- When a notification is received, the external system should do the proper accounting and ignore further notifications (e.g. due to bugs in either system)

- The external system should obviously not send funds from a tracked account before 
internal accounting of the payment is completed.

### Future improvements/discussion/todo points:

- Partial payment notification. Some external systems may be interested in knowing if
a payment has been made below the requested minimum. This should probably be a separate
message type to help prevent confusion in the external system (such as recording the
partial amount as a full payment)

- Could potentially support block-handoff and track confirmation of the send block rather than account/amount. This idea is explained here: https://forum.nano.org/t/new-state-block-design/892/17

- Add unit tests
