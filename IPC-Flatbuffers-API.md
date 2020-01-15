
# Status

### Done

- Integrate the Flatbuffers library into the node
- New IPC encoding type
- NodeJS test client framework to validate interoperability (scope is for internal testing only)
- Auto-generate source files from schema in CMake
  - A dependency between FBS and generated header files is established using a custom command. When an FBS file is changed, recompiling the node will automatically regenerate the header files.
- Implement an IPC handler that understands the flatbuffer encoding
  - Use asio's scatter/gather API to avoid first moving the header+body to a vector
- An IPC action handler with support for both Flatbuffers builders (most efficient) and Flatbuffers Object API (more convenient)
- TOML config for Flatbuffers knobs, such as a message verification flag.
- Submit PR to Flatbuffers to fix empty-vector JSON serialization: https://github.com/google/flatbuffers/pull/5653
- RPC SSL support restored (broke some time during v19)
- Make IPC server shutdown/close gracefully (like was done with sockets) instead of risk failing with exceptions.
- Define overall message structure
  - Must be suitable for IPC, REST and possibly WebSocket clients
  - Basic proposal is to use an envelope/message approach where the envelope will minimally contain the message type. The WebSocket envelope would include a correlation ID as well. Request envelopes is a common extension point, allowing out-of-band info such as API keys (as HTTP headers are not available for IPC clients). Response envelopes may contain other out-of-band information, such as timing.
  - Error handling: The envelope should have a consistent layout; an error message type, then an error object with code and message
- REST gateway
  - Ideally we want a robust embedded web server which supports endpoints. The first iteration will reuse the HTTP server we have for RPC 1.0. However, persistent connections should be implemented as the current design of disconnecting after every request is inefficient and consumes file descriptors (separate PR)
  - Using namespaces in Flatbuffers IDL means messages names such as "accounts_History", which is not ideal. On option is to support injection of message type based on endpoint path. For instance `api/v2/accounts/History`
- Add multi-writer queue and strands to the IPC server
- Full duplex IPC messaging. Enables a model where the node is always the server, but the node can still initiate requests.
  - Useful for the wallet split, which will need pending notifications (polling is too slow)
- Multi-writer and strands on ipc client as well
- CMake on Windows need some work regarding auto-generation of source files

### Not started

- Documentation
  - All actions should have well-defined error responses. Can we generate from Flatbuffer source IDLs?
  - Some sort of programmer's guide for node coders (Flatbuffers docs are lacking in some areas)

### To be decided/unclear scope
- WebSocket gateway
  - Hook into existing WebSocket server in the node. Differentiate from subscriptions either by message inspection or using an endpoint (if supported by raw tcp WS as opposed to HTTP upgrade requests)
  - Must support correlation IDs

- Internal process API
  - [Schema model](https://github.com/cryptocode/notes/wiki/IPC-Flatbuffers-API#processes-and-the-ipc-service-model). Would need to implement node reconnect logic in external processes.
- Do we want authentication and authorization support? This would require SSL in combination with something like JWT. The upside is fine-grained access control to RPCs.

# Nano API: Flatbuffers over IPC 

This is a design proposal for establishing new internal and external APIs in the Nano node software.

Flatbuffers is proposed instead of protobuf since the former uses less memory and is much faster. Like protobuf, Flatbuffers has pros and cons compared to using a schemaless format like JSON.

* Statically typed schema. This has a strict definition, but allows for decent schema evolution. Because it's statically typed, the message type is not serialized. This means the IPC protocol must first serialize the message type. With JSON, the message type is known through the endpoints and discriminator fields (in our case, the action field)
* Much faster and memory efficient than json (https://google.github.io/flatbuffers/flatbuffers_benchmarks.html)
* Streaming is possible
* Flatbuffers (like protobuf) must compile the schema to generate (de)serializers, whereas JSON doesn't need a compilation step.

## Scope

- RPC 2.0 backbone
- REST/WebSocket/JSON gateways
- Process API

Out of scope:

- Schema definitions for RPC 2.0

## Definitions
An internal API is a set of messages communicated between node processes, such as the node and a wallet process. An external API is a set of messages meant for use by integrators. These should have extensive documentation and have a higher threshold for allowing breaking changes. Internal APIs can typically break between versions, since all executables are updated on each release. A process can use a mix of internal and public APIs.

## Relation to RPC 2.0

The proposed IPC changes would serve as the backbone for the planned RPC 2.0 refactoring. Combined with the REST/JSON gateway explained later, these changes allow clients to use proper JSON (as opposed to the ptree variation currently used, which is non-standard, slow and memory hungry)

RPC 2.0 queries and responses will be specified as `flatbuffer` tables, and with the proposed REST/JSON gateway, messages can be translated automatically to and from JSON.

## Required IPC enhancements

### Encoding
As of v20, the node's IPC mechanism offers a "legacy JSON" encoding which acts as a gateway to the RPC handler, along with a variation for executing unsafe commands.

This proposals adds two new encodings: `0x03 - flatbuffers` and `0x04 - flatbuffers_json`

### Connection model

The node is still the IPC server, whereas external processes are IPC clients. Both server and client initiated requests should be possible (see full-duplex messaging)

### Full duplex messaging

Full duplex messaging should be supported, following a similar design to that of WebSockets. As an example, this enables the node to receive work requests from an external wallet through an unsolicited IPC message.

However, request/reponse style calls are frequently the right programming model. The IPC api should offer a way to automatically pair up responses with requests.

Possible API:

```c++

	ipc.request(..., [](nano::ipc::buffer reponse)
	{
		...
	})


```

Internally, the IPC implementation can solve this using correlation ids in the messages.

#### Keepalives

An application-level keepalive message should be sent periodically both ways. This is required as TCP-level keepalives are not sufficient to keep a connection open on some network devices, and because it ensures that the process is actually able to respond to messages. This is similar to WebSocket ping/pong frames.

## REST/JSON gateway

Flatbuffer messages over IPC enable efficient messaging between node-related processes. However, integrators usually prefer dealing with REST calls exchanging JSON messages.

With this proposal, the node will provide a REST endpoint which will automatically translate between JSON requests and flatbuffer messages used internally. Integrators interested in better performance and less memory use can opt to use the Nano IPC protocol directly.

## WebSocket gateway

Similar to the REST gateway, a WebSocket gateway can be provided.

## Processes and the IPC Service model

The node currently starts child processes in an ad-hoc manner in the node and wallet entry points. This leads to code duplication, and is quite fragile. For instance, if the node is killed, child processes linger. When the node restarts, it's unable to start child processes because they already have ports open. Using an IPC service model, it should be possible for child processes to automatically shut down if the host process is gone. It could also be configured to keep running and reconnect to the node when it's restarted.

The node will contain a service manager configured using a TOML file that looks something like this:

`config-services.toml`

```text
[[service]]
name=rpc
path=nano-rpc-node

[[service]]
name=powserver
path=/usr/bin/nano-pow-server

# Communicate over the rest gateway instead of IPC
type=rest

# If the node doesn't respond in a timely fashion, shut down the process
orphaned=shutdown
```

An "IPC Service" is a process adhering to the Nano IPC/Flatbuffers protocol. We can also evaluate if the REST gateway can be used, making it easier to add services. This would require a config flag, like what is done for the powserver in the example above.


## Build system- and development process considerations

Like protobuffers, flatbuffers requires a compilation step to generate C++ code for the node. The input is a schema describing the various requests and responses. 

The compilation step can either be manual (if we check generated code into git) or automated in CMake.

### Generated code

We must decide whether or not to put generated files in the git repo or not. Both approaches are used and have pros and cons.

Add to git:

+ Developers don't need the flatbuffer toolchain
- Might get out of sync with schema

## Implementation details

### Error handling

The action handlers use C++ exceptions to communicate errors, by throwing `nano::error` objects. The rationale for throwing nano::error is that it already knows how to convert between common error types used in the node (error_code, boost::error_code) and it's possible to set custom messages.

Any error thrown from action handlers will be handled centrally to produce a common error response.

For instance, `throw nano::error(nano::error_rpc::invalid_balance);` will produce something like this when using the JSON gateway: 

```
{
    "message_type": "Error",
    "message": {
        "code": 24,
        "message": "Invalid balance number"
    }
}
```

A generic message can also be thrown, in which case the error code is 1, e.g. `throw nano::error("Invalid block type");`

### Building flatbuffer responses

Flatbuffers has a very fast encoding scheme, but this comes at the cost of having to build object graphs in a specific way. For IPC handlers where performance isn't critical, Flatbuffers offers a more convenient Object API.

#### Object API alternative

The generated object API produces classes with a "T" suffix.

Sample response code:

```
    nano_api::KeepAliveT ka;
    ka.sent = uint64_t (nano::milliseconds_since_epoch ());
    ...

    auto thing = std::make_unique<nano_api::ThingT> ();
    thing->name = "name of the thing";
    ka.things.push_back (std::move (thing));

   create_response (nano_api::KeepAlive::Pack (*fbb, &ka));
```

The JSON mapping would be something like this:

```
{
    "message_type": "KeepAlive",
    "message": {
        "sent": 1574533664334,
        "things": [
            {
                "name": "name of the thing"
            }
        ]
    }
}
```

#### Builder alternative
Using builders is the most efficient approach in terms of speed and memory consumption.

The basic rule is that anything referenced by a builder must be created before the builder. In the example below, the TopRepresentativeBuilder references a nano address. This address string must be created before creating the builder.

```
auto addr = fbb->CreateString ("nano_1...");
nano_api::TopRepresentativeBuilder builder (*fbb);
builder.add_address (addr);

create_response (builder);
```

All action handlers must finalize the root builder (the top-level object we send as the response) by calling `create_response`. This will wrap the response in a "response envelope" which contains the message type and a timestamp.

# Permissions

Sample file:

```
[[role]]
id = "process_admin"
allow = "api_service_stop"

[[role]]
id = "walletadmin"
allow = "wallet_read, wallet_write"

# Add some additional permissions to the default user
# This is used when no credentials are given
[[user]]
allow = "wallet_seed_change, epoch_upgrade, wallet_read"

# The default user can also be set to bare. That way, a node can be
# exposed with a limited set of default permissions.
#bare = true

[[user]]
id = "mywalletuser"
# Inherit all the permissions from these roles
roles = "process_admin, walletadmin"
# Add additional permissions for this specific user
allow = "wallet_seed_change, epoch_upgrade"
#deny = "wallet_read"

[[user]]
id = "epoch-user"
# Add specific permission for this user
allow = "epoch_upgrade"
# Do not inherit any default permissions. This is useful
# for making users with a explicit set of minimum permissions.
bare = true
```
