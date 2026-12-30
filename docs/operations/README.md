# Operations

## Middleware setup

Add only the middleware your application needs to its ASGI pipeline. Configure exact CORS origins
and allow only the methods and request headers required by the browser client. Credentialed CORS
requires explicit origins; wildcard plus credentials is rejected.

Gzip is for buffered text and JSON-like responses. Set a threshold appropriate to the application.
Streaming, already encoded, partial, and no-body responses pass through unchanged. Compression is
performed within each application worker.

For adaptive concurrency, set `maximum_limit` below Core's hard concurrent-request cap. Tune the
observation window and thresholds using representative application latency; the controller uses
handler duration and maintains independent state in each process. It returns `503` plus `Retry-After`
when the local limit is full.

## Edge routing and shutdown

This package does not terminate TLS, route between services, or enforce cross-replica limits. Run a
Gateway API controller or another edge proxy separately. The deployment guide covers the supplied
NGINX Gateway Fabric example. Core owns ASGI request draining during shutdown; middleware does not
install process signal handlers.

## Verification

Unit tests exercise CORS, compression, and admission behavior through Core's ASGI protocol. They do
not establish Kubernetes routing, ingress TLS, browser compatibility, or multi-worker behavior.
Validate those in a disposable deployment using the selected controller and application topology.
