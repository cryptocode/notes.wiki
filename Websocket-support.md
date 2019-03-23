# WebSocket Support
_Version 19.0+_

The Nano node offers notification of confirmed blocks over Websockets. This offers higher throughput over the HTTP callback, and requires a single connection instead of one connection for every block.

The HTTP callback is still available and both mechanisms can be used at the same time.

# Example

A sample client is available at https://github.com/cryptocode/nano-websocket-sample-nodejs/blob/master/index.js

## Configuration
A new "websocket" entry is added to config.json:

```
"node": {
    "websocket": {
        "enable": "true",
        "address": "::1",
        "port": "7078"
    },
}
```

With the above configuration, localhost clients should connect to `ws://[::1]:7078`

## Subscribe and unsubscribe
To subscribe to all confirmed blocks:

```
{
	"action": "subscribe",
	"topic": "confirmation"
}
```

To unsubscribe:
```
{
	"action": "unsubscribe",
	"topic": "confirmation"
}
```

Future versions may include account filtering and additional topics.

### Optional acknowledgement
All WebSocket actions can request an acknowledgement.

```
{
	"action": "subscribe", 
	"topic": "confirmation", 
	"ack": true,
	"id": "optional unique id"
}
```

If the subscription succeeds, the following message will be sent back (note that no message ordering is guaranteed):

```
{
	"ack": "subscribe",
	"time": "1552766057328",
	"id": "optional unique id"
}
```

## Sample result

**Note the differences from the HTTP callback:**

* The "block" contains JSON instead of an escaped string. This makes parsing easier.
* The JSON received by the client contains a topic, event time (milliseconds since epoch) and the message itself. Future versions of the node may offer more topics, as well as filtering capabilities.
* Subtype is part of block (if it's a state block)
* There is no "is_send" property since "subtype" signifies the intent for state blocks.

```
{
	"topic": "confirmation",
	"time": "1552766057328",
	"message": {
	    "account": "xrb_16c4ush661bbn2hxc6iqrunwoyqt95in4hmw6uw7tk37yfyi77s7dyxaw8ce",
	    "amount": "1000000000000000000000000",
	    "hash": "3E746498A3DBF5DF9CB498E00B8C9B20769112498E35EF23B3C0EF46DCF192EA",
	    "block": {
	        "type": "state",
	        "subtype": "send"
	        "account": "xrb_16c4ush661bbn2hxc6iqrunwoyqt95in4hmw6uw7tk37yfyi77s7dyxaw8ce",
	        "previous": "21EE146C2EAD2CA30D84C43A5EEF4BCEC90F103E45905F254336E8CF591330D3",
	        "representative": "xrb_3dmtrrws3pocycmbqwawk6xs7446qxa36fcncush4s1pejk16ksbmakis32c",
	        "balance": "135902000000000000000000000000",
	        "link": "1942DE5E420129A193D51217C6E9CAFAFA38E1413E7C26F85D4825F37D029725",
	        "link_as_account": "xrb_16c4ush661bbn2hxc6iqrunwoyqt95in4hmw6uw7tk37yfyi77s7dyxaw8ce",
	        "signature": "CD585FC15C50BC589B9C41C5D632B26E1C66744E97DCEDA878342E10D2C219CD7BCF5F49117F29E94B6B1C8D85794DACE2CAE14D6E6C944167E7F381368CD208",
	        "work": "466ac84fc9edd4b3"
	    }
    }
}
```