In order to use TLS, Nano must be built with the following cmake cache flag set to `ON`:

    RAIBLOCKS_SECURE_RPC

OpenSSL must be installed on the system. When running cmake initally, you may need to set `-DOPENSSL_ROOT_DIR` as well, depending on your system.

The following RPC config enables TLS:

```
    "rpc": {
        "address": "::ffff:0.0.0.0",
        "port": "9076",
        "enable_control": "true",
        "frontier_request_limit": "16384",
        "chain_request_limit": "16384",
        "secure": {
            "version": "1",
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
The server_cert_path setting can be a single server certificate, or a chain file if using a intermediate CA.

In this test, we'll generate a simple self-signed certificate. 

There are many ways to do this, but let's use openssl req and generate a cert and a password protected keyfile:

    openssl req -newkey rsa:2048 -keyout server.key.pem -x509 -days 3650 -out server.cert.pem

The passphrase must be added to `server_key_passphrase`. Pass -nodes if you don't want a password.

openssl will now ask you for a bunch of cert input. For the server cert, only **Common Name** is important. Make sure you set it to the fully qualified domain name (which, for testing, you can add to your hosts file)

    Country Name (2 letter code) []:US
    State or Province Name (full name) []:
    Locality Name (eg, city) []:
    Organization Name (eg, company) []:MyNanoRPCServer
    Organizational Unit Name (eg, section) []:MyNanoThing
    Common Name (eg, fully qualified host name) []:www.example.com
    Email Address []:

# Testing client certificates with Postman

## Configure Postman
Use the *full* version of Postman, not the Chrome extension.

In settings, select the Certificates tab. Add the cert.pem and key.pem files. 

The host MUST be the same as the hostname used in Common Name when generating the server certificate. 

Add this hostname to your hosts-file if it's different from the machine's hostname.

## Make a call

Create a raw json POST request to `http://www.example.com` with the following body:

    {  
        "action": "block_count"  
    }