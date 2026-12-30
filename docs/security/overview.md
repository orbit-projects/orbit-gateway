# Security

## CORS

Use exact trusted origins and the smallest required method and header allowlists. Do not combine
wildcard origins with credentials. CORS controls browser access; it does not authenticate callers or
replace route authorization. The middleware rejects duplicate Origin and ambiguous preflight policy
fields instead of reflecting them.

## Compression and admission

Gzip changes response representation and is limited to eligible buffered text and JSON-like bodies.
Review whether a route's content is suitable for compression, especially when secrets and
attacker-controlled text share a response. The middleware does not provide response-size limits.

Adaptive concurrency is process-local overload control, not a security boundary or distributed
quota. Keep the application hard request limit and edge proxy connection controls enabled.

## Edge and reporting

Use the edge controller to terminate TLS and apply network policy. The Python middleware does not
provision certificates, authenticate services, or configure a cluster. Follow the repository
[security policy](../../SECURITY.md) to report vulnerabilities.
