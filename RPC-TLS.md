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
            "server_key_passphrase": "test",
            "server_cert_path": "tls/server.cert.pem",
            "server_key_path": "tls/server.key.pem",
            "server_dh_path": "tls/dh1024.pem",
            "client_certs_path": "tls/clients"
        }
    }
```

