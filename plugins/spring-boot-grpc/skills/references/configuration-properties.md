# Configuration Properties Reference

Reference: Spring Boot 4 — Spring gRPC
Source: https://docs.spring.io/spring-grpc/reference/appendix.html

## Server Properties

Prefix: `spring.grpc.server`

| Property | Description | Default |
|---|---|---|
| `port` | gRPC server port | `9090` |
| `servlet.enabled` | Enable Servlet transport | `false` |
| `in-process.name` | InProcess server name | |
| `ssl.enabled` | Enable TLS | `false` |
| `ssl.cert-chain` | PEM certificate chain resource path | |
| `ssl.private-key` | PEM private key resource path | |
| `ssl.private-key-password` | Private key passphrase | |
| `health.enabled` | Enable health check service | `true` |
| `reflection.enabled` | Enable reflection service | `false` |
| `max-inbound-message-size` | Maximum inbound message size | `4MB` |
| `max-inbound-metadata-size` | Maximum inbound metadata size | `8KB` |
| `keep-alive-time` | Server keep-alive time | |
| `keep-alive-timeout` | Server keep-alive timeout | |
| `permit-keep-alive-without-calls` | Allow keep-alive without active calls | `false` |
| `permit-keep-alive-time` | Minimum time between client keep-alive pings | |

## Client Properties

Prefix: `spring.grpc.client.<name>`

| Property | Description | Default |
|---|---|---|
| `<name>.address` | Channel address URI | |
| `<name>.target` | Full gRPC target string | |
| `<name>.negotiation-type` | `PLAINTEXT` or `TLS` | `PLAINTEXT` |
| `<name>.default-load-balancing-policy` | Load balancing policy | `pick_first` |
| `<name>.ssl.trust-cert` | Trusted CA certificate path | |
| `<name>.ssl.client-cert` | Client certificate path (mTLS) | |
| `<name>.ssl.client-key` | Client key path (mTLS) | |
| `<name>.max-inbound-message-size` | Max inbound message size | `4MB` |
| `<name>.max-inbound-metadata-size` | Max inbound metadata size | `8KB` |
| `<name>.keep-alive-time` | Client keep-alive time | |
| `<name>.keep-alive-timeout` | Client keep-alive timeout | |
| `<name>.keep-alive-without-calls` | Send keep-alive without active calls | `false` |

## Channel Address Format

```
static://host:port
dns://host:port
in-process://name
```

## Transport Comparison

| Transport | Port | Streaming | TLS | Use Case |
|---|---|---|---|---|
| Netty | 9090 | Full | Yes | Production, all features |
| Servlet | 8080 (shared) | Full | Via Tomcat | Same port as web app |
| InProcess | None | Full | No | Testing, same-JVM |
