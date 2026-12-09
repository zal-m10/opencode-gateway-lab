# Investigation ledger

## Observed or reported

- Local gateway logs recorded HTTP 429 FreeUsageLimitError and distinct WARP egress prefixes.
- The user reports that all models tried in the gateway dashboard, including Big Pickle, return 429. The user also reports their Android OpenCode application works without manual login or API key entry.
- A bounded network comparison found 9 of 10 supplied proxies passed an IP-echo check; one had an SSL error. Only one working proxy carried an inference request. That request and the direct control both returned 429. The comparison omitted the public Bearer/header context and therefore was not an application-equivalent test. No proxy credentials or IP list are published.
- A user-supplied static-analysis report reconstructs default Big Pickle behavior from Android metadata and upstream 2.0.20 source. It explicitly does not capture the active phone request, selected model, or runtime. Its linked evidence bundle was not supplied with the report.

## Source findings

- internal/gateway/gateway.go defines anonymousZenKey as public.
- internal/gateway/upstream.go upstreamRequest sets Bearer authentication for non-Anthropic requests.
- internal/models/discovery.go IsV1Upstream classifies origins ending /zen as v1.
- internal/gateway/upstream.go chooses setV1Headers for that origin; other origins use setV2Headers.
- The deployed configuration used /inference as the anonymous origin and /zen as the Zen origin. No live configuration or secret is included here.

## Hypotheses, not conclusions

Endpoint/header/protocol compatibility may differ between gateway and phone. Neither global free-tier exhaustion nor per-prefix metering is established by the observations above. Device cleanup success and its effect on quotas were not demonstrated by logs of replacement exits alone.

## Next evidence

Obtain one sanitized successful phone transaction plus the actual active engine version and effective provider configuration. Separate principal inference from title/compaction requests. Keep endpoint, model, headers and payload fixed when testing one compatibility difference. Respect Retry-After and upstream usage limits; do not rotate identities to evade limits.

## Snapshot limitations

No inference success is claimed. Cleanup and replacement currently run asynchronously, so deletion before registration is not guaranteed. Existing comments in inherited/experimental source are not independent evidence of upstream enforcement. The Dockerfile uses a fixed linux/amd64 builder. This publication does not modify or redeploy the live service.
