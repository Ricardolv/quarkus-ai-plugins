# TLS and Security — Quarkus gRPC

## Server-side TLS (PEM)

To enable TLS on the gRPC server, provide a certificate and key and disable plaintext:

```properties
quarkus.grpc.server.ssl.certificate=tls/server.pem
quarkus.grpc.server.ssl.key=tls/server.key

quarkus.grpc.server.plain-text=false
```

If you expose gRPC and HTTP on the **same port**, you’ll commonly set:

```properties
quarkus.grpc.server.use-separate-server=false
quarkus.grpc.server.plain-text=false
```

## Server-side TLS (trust store + mTLS)

For **mutual TLS (mTLS)**, configure the server trust store and require client auth:

```properties
quarkus.grpc.server.ssl.certificate=tls/server.pem
quarkus.grpc.server.ssl.key=tls/server.key

quarkus.grpc.server.ssl.trust-store=tls/ca.jks
quarkus.grpc.server.ssl.trust-store-password=${GRPC_SERVER_TRUSTSTORE_PASSWORD}

quarkus.grpc.server.ssl.client-auth=REQUIRED
quarkus.grpc.server.plain-text=false
```

## Client-side TLS (classic SSL config)

At minimum, the client needs a trust store (or CA cert) to validate the server certificate:

```properties
quarkus.grpc.clients.greeter.host=localhost
quarkus.grpc.clients.greeter.plain-text=false

# Path may be a classpath resource (src/main/resources/...) or an external file
quarkus.grpc.clients.greeter.ssl.trust-store=tls/ca.pem
```

For **mTLS** (client cert + key):

```properties
quarkus.grpc.clients.greeter.host=localhost
quarkus.grpc.clients.greeter.plain-text=false

quarkus.grpc.clients.greeter.ssl.certificate=tls/client.pem
quarkus.grpc.clients.greeter.ssl.key=tls/client.key
quarkus.grpc.clients.greeter.ssl.trust-store=tls/ca.pem
```

Notes:
- When SSL/TLS is configured, `plain-text` is disabled automatically, but explicitly setting `plain-text=false` is a good safety net.
- Prefer environment variable expressions for passwords and secrets (no hardcoding).

## TLS Registry Integration (recommended for larger apps)

Quarkus provides a **TLS Registry** (`quarkus.tls.*`) for centralized key/trust material configuration. This is especially useful when multiple clients/services share the same TLS settings.

Example (client + server buckets):

```properties
# Server TLS bucket
quarkus.tls.my-server.key-store.p12.path=target/certs/grpc-keystore.p12
quarkus.tls.my-server.key-store.p12.password=${SERVER_KEYSTORE_PASSWORD}
quarkus.tls.my-server.trust-store.p12.path=target/certs/grpc-server-truststore.p12
quarkus.tls.my-server.trust-store.p12.password=${SERVER_TRUSTSTORE_PASSWORD}

# Client TLS bucket
quarkus.tls.my-client.trust-store.p12.path=target/certs/grpc-client-truststore.p12
quarkus.tls.my-client.trust-store.p12.password=${CLIENT_TRUSTSTORE_PASSWORD}
quarkus.tls.my-client.key-store.p12.path=target/certs/grpc-client-keystore.p12
quarkus.tls.my-client.key-store.p12.password=${CLIENT_KEYSTORE_PASSWORD}

# Wire buckets
quarkus.grpc.clients.greeter.plain-text=false
quarkus.grpc.clients.greeter.tls-configuration-name=my-client

quarkus.http.tls-configuration-name=my-server
quarkus.http.ssl.client-auth=REQUIRED
quarkus.http.insecure-requests=disabled

quarkus.grpc.server.use-separate-server=false
quarkus.grpc.server.plain-text=false
```

## Application-level Auth (beyond TLS)

TLS/mTLS authenticates the **transport** (server and optionally client identity). For application-level authorization:

- Use a **server interceptor** to:
  - read metadata headers (e.g., `authorization`, `x-request-id`)
  - validate JWTs / API keys
  - reject calls early with `Status.UNAUTHENTICATED` or `Status.PERMISSION_DENIED`

See `grpc-server.md` for interceptor examples.

## Common Pitfalls

- **Plaintext vs TLS mismatch**: client uses `plain-text=true` while server requires TLS (or vice versa) → `UNAVAILABLE`.
- **Wrong SNI/hostnames**: certificate CN/SAN doesn’t match the client host → handshake failures.
- **Ingress/proxy not HTTP/2 capable**: gRPC requires HTTP/2 end-to-end; verify your gateway supports it.
- **Hardcoded secrets**: always inject passwords through `${ENV_VAR}`.
