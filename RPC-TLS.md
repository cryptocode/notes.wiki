In order to use HTTPS (TLS), Nano must be built with the following cmake cache flag set to `ON` (use ccmake or CMake GUI):

    RAIBLOCKS_SECURE_RPC

OpenSSL must be installed. When running cmake initially, you may need to set `-DOPENSSL_ROOT_DIR` as well, depending on your system.

The following RPC config enables TLS (the "secure" config node is optional):

```
    "rpc": {
        "address": "::ffff:0.0.0.0",
        "port": "7076",
        "enable_control": "true",
        "frontier_request_limit": "16384",
        "chain_request_limit": "16384",
        "secure": {
            "enable": "true",
            "verbose_logging": "true",
            "server_cert_path": "tls/server.cert.pem",
            "server_key_path": "tls/server.key.pem",
            "server_key_passphrase": "test",
            "server_dh_path": "tls/dh1024.pem",
            "client_certs_path": "tls/clients"
        }
    }
```

# Testing with a self-signed server certificate
The `server_cert_path` setting can be a single server certificate, or a chain file if using an intermediate CA.

In this test, we'll generate a simple self-signed certificate. 

There are many ways to do this, but let's use openssl req and generate a cert and a password protected keyfile:

    openssl req -newkey rsa:2048 -keyout server.key.pem -x509 -days 3650 -out server.cert.pem

The passphrase must be added to `server_key_passphrase`. Pass `-nodes` if you don't want a password.

openssl will now ask you for a bunch of cert input. For the server cert, only **Common Name** is important. Make sure you set it to the fully qualified domain name (which, for testing, you should add to your hosts file)

    Country Name (2 letter code) []:US
    State or Province Name (full name) []:
    Locality Name (eg, city) []:
    Organization Name (eg, company) []:MyNanoRPCServer
    Organizational Unit Name (eg, section) []:MyNanoThing
    Common Name (eg, fully qualified host name) []:www.example.com
    Email Address []:

When testing from a client, you now use `https://www.example.com:7076`

We also need to generate a Diffie-Hellman params file:

     openssl dhparam -out dh1024.pem 1024

# Client certificates (optional)

If a directory is specified in `client_certs_path`, only clients with trusted client certificates will be able to connect.

By trusted, we mean any client with a client certificate that's also installed in `client_certs_path`.

Revoking access is a simple matter of removing the client certificate file on the server side.

## Generate and install client certificates
Repeat the following process for each client/user you want to grant access:

    $ cd tls/clients
    $ openssl req -newkey rsa:2048 -nodes -keyout rpcuser1.key.pem -x509 -days 365 -out rpcuser1.cert.pem

The common name **must** be unique and should be something descriptive, like "rpc.user.1"

For efficiency reasons, the client cert must be renamed to its subject hash (or use a softlink)

    $ openssl x509 -in rpcuser1.cert.pem -noout -subject_hash
      0fb8533c
    $ ln -s rpcuser1.cert.pem 0fb8533c.0

Distribute the client certificate and key file to the RPC user.

## Testing client certificates with Postman
Use the *full* version of Postman, not the Chrome extension.

In settings, select the Certificates tab. Add the cert.pem and key.pem files. 

The host **must** be the same as the hostname used in Common Name when generating the server certificate. 

Add this hostname to your hosts file if it's different from the machine hostname.

## Make a call

Create a raw json POST request to `https://www.example.com:7076` with the following body:

    {  
        "action": "block_count"  
    }

If you get an error, check the node log file. Make sure the client certificates are installed. 

## Other clients

Some clients may want a single PEM file:

    cat rpcuser1.cert.pem rpcuser1.key.pem > rpcuser1.pem

## Cavaets

Outgoing RPC callbacks are not covered by this implementation. However, if there's a need for supporting HTTPS callbacks, this can be added with relative ease.

## Possible extensions

Mapping client certificate CN values to users can be used to implement an authorization system where some users have access to more functionality than others. The same mechanism should ideally support a login API for use cases where client certificates are not appropriate.