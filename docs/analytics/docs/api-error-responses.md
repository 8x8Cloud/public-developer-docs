# API Error Responses and Rate Limits

This page describes the error responses that the Analytics API gateway returns on its own — as opposed to errors produced by the individual APIs, which are documented on each API's page — and the rate-limit headers that accompany requests to rate-limited APIs.

## Gateway error responses

When the gateway cannot complete a request against the backend service, it answers with its own JSON error body:

```json
{
  "timestamp": "2026-08-25T10:03:50.341Z",
  "status": 502,
  "error": "Bad Gateway",
  "message": "No message available",
  "path": "/analytics/cc/v8/historical-metrics/report-types"
}
```

| Field | Meaning |
| --- | --- |
| `timestamp` | When the error was produced, as an ISO-8601 UTC instant with millisecond precision (for example `2026-08-25T10:03:50.341Z`). Parse it as ISO-8601. |
| `status` | The HTTP status code, repeated in the body. |
| `error` | The standard reason phrase for the status. |
| `message` | A short description; `No message available` for gateway-level failures. |
| `path` | The request path that failed. Absent on rate-limit (`429`) responses. |

The status code identifies where the failure was:

| Status | Meaning | Retry? |
| --- | --- | --- |
| `502 Bad Gateway` | The gateway could not reach the backend at all: the connection was refused or timed out, the host could not be resolved, no healthy backend instance was available, or the connection dropped mid-exchange. | Yes, after a short backoff. |
| `504 Gateway Timeout` | The backend was reached but did not answer within the gateway's time budget. | Yes, after a short backoff. Consider narrowing the request (shorter date range, fewer metrics) if it repeats. |
| `429 Too Many Requests` | The request exceeded a rate limit — see below. | Yes, once the window shown in the `X-RateLimit-Reset-*` header has passed. |

A `5xx` status produced by the backend service itself is forwarded unchanged, so a `500 Internal Server Error` in a response comes from the API you called, not from the gateway.

> 🚧 **Rely on the status code, not on the body, for `502` and `504`**
>
> Requests reach the gateway through 8x8's edge network, which substitutes its own error document for a `502` or `504` produced by an origin. Clients that request JSON (`Accept: application/json`) receive the edge's own JSON error object — it also carries a matching `status` field, but its other fields differ from the schema above — and other clients receive an HTML page. The status code and a `Retry-After` header are preserved either way, so a body that parses as JSON is not necessarily the gateway body described above. Treat `502`/`504` as retryable on the status alone; do not parse their body. A `429` and every `4xx`/`500` pass through with the JSON body intact.

> 📘 **Change history**
>
> Three details changed in the current gateway. Earlier versions: (1) answered every backend-connection failure with `500 Internal Server Error` where the current gateway distinguishes `502` and `504`; (2) rate-limited requests were always rejected with HTTP `429`, but the body's `message` field carried the literal string `"429"` instead of `"Too Many Requests"`; (3) `timestamp` was a JSON number of milliseconds since the epoch (for example `1787650825370`) instead of an ISO-8601 string. In every version the HTTP status line and the body's `status` field agree. Clients that parse these fields should accept the forms described on this page.

## Rate limiting

Rate-limited APIs (for example the Contact Center historical and realtime metrics APIs) enforce one or more limits per API — typically a global limit per interval plus a per-caller limit. A request that exceeds any of them is rejected with `429 Too Many Requests` and a body of the form:

```json
{
  "timestamp": "2026-08-25T10:03:50.341Z",
  "status": 429,
  "error": "Too Many Requests",
  "message": "Too Many Requests"
}
```

Every response from a rate-limited API — successful or not — carries one set of headers per limit that applies to the request:

| Header | Meaning |
| --- | --- |
| `X-RateLimit-Limit-<policy>` | The maximum number of requests allowed in the window. |
| `X-RateLimit-Remaining-<policy>` | How many requests remain in the current window. |
| `X-RateLimit-Reset-<policy>` | Milliseconds until the current window resets. |

`<policy>` identifies the limit the headers refer to; it is a stable string for a given API, limit and caller, but its exact form is not part of the contract and may change. Read the header names by prefix (`X-RateLimit-Remaining-`) rather than matching them literally, and back off until the smallest `X-RateLimit-Reset-*` value has elapsed when any `X-RateLimit-Remaining-*` value reaches `0`.

> 🚧 **Don't retry in a tight loop**
>
> A `429` means the window is exhausted; retrying immediately only consumes the next window faster. Wait for the reset interval, then resume.
