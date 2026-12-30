# Architecture and boundaries

`orbit-gateway` provides optional middleware for Orbit's native ASGI runtime: CORS policy, gzip
response compression, and adaptive in-process admission control. Each middleware is installed only
when the application adds it to the ASGI pipeline. Core owns the middleware contract and application
lifecycle; this package does not run a reverse proxy.

CORS uses an explicit origin policy and validates preflight methods and headers. Wildcard origins
cannot be combined with credentials. The middleware rejects ambiguous duplicate Origin and preflight
fields, bounds policy/request parsing, and merges its `Vary` dimension with existing response values.

Gzip applies only to eligible buffered text or JSON-like responses. It skips streaming, already
encoded, partial, and no-body responses, and removes stale content length. `Accept-Encoding` parsing
is bounded and honors explicit gzip quality over a wildcard.

Adaptive concurrency tracks application handler duration and updates a process-local request limit
from a rolling sample. It is not socket RTT or distributed admission control. Keep its maximum below
Core's hard request cap and use an edge proxy for connection and cross-worker limits. Kubernetes
Gateway API deployment is separate; see the [NGINX Gateway Fabric guide](../deployment/nginx-gateway-fabric.md).
