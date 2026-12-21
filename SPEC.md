# MCP SearXNG — Specification

## Overview

An MCP (Model Context Protocol) server for [SearXNG](https://docs.searxng.org/).  
This server exposes SearXNG search functionality through the MCP protocol using a **hybrid** set of transports: a local **stdio** transport (the default) and a remote **Streamable HTTP** transport (`-mode http`). The same binary selects its launch mode at startup, so it can run as a local subprocess or as a remote server.

## Key Differentiators

- **Hybrid transport** — a single binary supports both **stdio** (default) and **Streamable HTTP** (remote), selected via `-mode http|stdio` or the `MODE` env var.
- **No built-in authentication** — there is no OAuth2. In HTTP mode the server is a read-only search proxy deployed behind a TLS-terminating reverse proxy; in stdio mode it is an OS-local process whose authorization is inherited from the OS user/environment.
- **Mode-aware logging** — HTTP mode logs to stdout (always on); stdio mode logs to a file only when enabled, and never corrupts the stdio channel.
- **Full query parameter support** — exposes SearXNG search parameters including categories, language, time range, safe search, and pagination.

## Launch Mode / Transport Decision (M02)

The server is a **Hybrid** MCP server (M06): one binary that binds whichever transport the operator selects at startup. This avoids forcing every user to either install a local daemon or expose a public endpoint.

| Mode | Transport | Default | Use case |
|------|-----------|---------|----------|
| `stdio` | `mcp.StdioTransport` | **yes** | Local subprocess spawned by an MCP client on the same machine |
| `http` | Streamable HTTP | no | Remote server deployed once behind TLS and shared by many clients |

Selection precedence: the **`-mode`** CLI flag overrides the **`MODE`** env var; the env var overrides the built-in default of `stdio`.

- **`stdio`** — the MCP protocol flows over stdin/stdout. There is **no** HTTP middleware, **no** rate limiting (the process is local and trusted), and logging is file-based (see [Logging](#logging)).
- **`http`** — the server exposes the MCP Streamable HTTP handler on `LISTEN_ADDR` (default `:8080`), wrapped in the full HTTP middleware chain (recovery → metrics → rate limit → body limit → logging → client-IP) plus `GET /healthz`. Rate limiting and body limits apply only in this mode.

Both modes share the same tool set, the same internal observability listener, and the same transport-agnostic per-tool access log.

## Authentication Decision (M03)

The server implements **no OAuth2** and carries no user credentials. Access control is delegated to the transport's trust boundary:

- **`-mode http`** — a read-only search proxy intended to sit behind a TLS-terminating reverse proxy that performs authentication (or on an internal network with restricted access). The public endpoint is protected by two-tier rate limiting.
- **`-mode stdio`** — an OS-local process spawned by the calling client. Authorization is inherited from the OS user and environment that launch it; the process is trusted and not rate limited.

## Architecture

```
┌──────────────────┐      MCP (stdio OR Streamable HTTP)  ┌───────────────────────┐
│  MCP Client      │  ◄────────────────────────────────►  │  mcp-searxng          │
│  (AI Assistant)  │                                       │  (Go server, hybrid)  │
└──────────────────┘                                       └──────┬────────────────
                                                                 │ HTTP (no auth)
                                                                 ▼
                                                      ┌───────────────────────┐
                                                      │  SearXNG Instance     │
                                                      │  Search API           │
                                                      └───────────────────────┘
```

The client may connect over **stdio** (local subprocess) or **Streamable HTTP** (remote). In both cases the server calls the SearXNG Search API over HTTP with no per-request authentication.

## Technology Stack

| Component         | Choice                                                          |
|-------------------|-----------------------------------------------------------------|
| Language          | Go                                                              |
| MCP SDK           | `github.com/modelcontextprotocol/go-sdk`                        |
| Transport         | Hybrid: stdio (default) + Streamable HTTP (MCP spec 2025-03-26+) |
| HTTP Router       | `net/http` standard library + middleware pattern (HTTP mode)    |
| Tool Registration | `handlers/registration.go` — `RegisterToolsWithSource(srv, metrics, logger, svc, source)` |
| DI Pattern        | Explicit constructor injection (no context-based lookups)       |
| Metrics           | Prometheus (Go runtime + custom MCP metrics) on `INTERNAL_ADDR` (default `:8081`) |

## Configuration (Environment Variables)

| Variable               | Required | Default | Description                          |
|------------------------|----------|---------|--------------------------------------|
| `SEARXNG_URL`          | Yes      | —       | Base URL of the SearXNG instance (e.g. `http://searxng:8888`) |
| `MODE`                 | No       | `stdio` | Launch mode: `http` or `stdio` (overridden by the `-mode` CLI flag) |
| `LISTEN_ADDR`          | No       | `:8080` | TCP address for the MCP Streamable HTTP listener (HTTP mode only) |
| `INTERNAL_ADDR`        | No       | `:8081` | TCP address for the internal observability listener (`/metrics`, and `/healthz` in stdio mode); bound in **both** modes |
| `PROMETHEUS_METRICS_ADDR` | No    | (deprecated) | **Deprecated** legacy alias for `INTERNAL_ADDR`; honored only when `INTERNAL_ADDR` is unset |
| `LOG_LEVEL`            | No       | (unset) | Log level (`debug`, `info`, `warn`, `error`, `fatal`, `panic`). `nil` when unset. HTTP mode defaults to `info`; in stdio mode setting it enables file logging |
| `LOG_FORMAT`           | No       | `text`  | Log format: `text` (default) or `json` |
| `LOG_FILENAME`         | No       | (empty) | Log file path; when set, logs are appended to this file (created with `0600` permissions) instead of stdout |
| `RATE_LIMIT_GLOBAL`    | No       | `100`   | Global rate limit (requests/second) — HTTP mode only |
| `RATE_LIMIT_PER_CLIENT`| No       | `10`    | Per-client IP rate limit (requests/second) — HTTP mode only |
| `WRITE_TIMEOUT`        | No       | `60s`   | HTTP write timeout (Go duration, e.g. `60s`, `5m`) — HTTP mode only |

In HTTP mode the MCP server listens on the `/` HTTP path via the Streamable HTTP handler; `GET /healthz` is also exposed on the main listener (bypassing all middleware).

## MCP Tools

### Tool metadata (Annotations & Instructions)

Every tool is described by MCP `Annotations` (hints) plus a per-tool `Description` that doubles as the natural-language instruction guide for the calling model. The annotations tell clients how to treat each tool (read-only, idempotent, open-world, non-destructive); the `Description` is the natural-language guide for the model on how and when to use each tool.

> Note: the pinned MCP SDK (`go-sdk v1.9.1`) exposes no dedicated per-tool `Instructions` field, so the instruction guide is carried in each tool's `Description`.

| Tool             | Title            | readOnlyHint | destructiveHint | idempotentHint | openWorldHint |
|------------------|------------------|--------------|-----------------|----------------|---------------|
| `search`         | Search the web   | true         | nil             | true           | true          |
| `search_news`    | Search news      | true         | nil             | true           | true          |
| `search_images`  | Search images    | true         | nil             | true           | true          |
| `search_videos`  | Search videos    | true         | nil             | true           | true          |
| `search_music`   | Search music     | true         | nil             | true           | true          |

All search tools share the same hint profile:

- `title` — human-readable display name (shown to users before `name`).
- `readOnlyHint = true` — the tool never modifies its environment.
- `destructiveHint = nil` — not destructive (no write/delete side effects).
- `idempotentHint = true` — calling repeatedly with the same arguments has no additional effect.
- `openWorldHint = true` — the tool interacts with an open world of external entities (the whole web).

**Per-tool `Description` (instruction guide for the calling model, set on each tool):**

- `search` — Use for general web queries when you need current information, definitions, facts, or links. Provide a concise `query`; optionally narrow with `categories`, `language`, `time_range`, `safesearch`, or `max_results`. Prefer this tool unless the user clearly wants news, images, videos, or music.
- `search_news` — Use when the user wants recent news or time-sensitive current events. Presets `categories=["news"]` and `time_range="day"`; pass a targeted `query` and optional `language`/`max_results`.
- `search_images` — Use when the user wants pictures, photos, or visual content. Presets `categories=["images"]`; pass a descriptive `query` and optional `language`/`max_results`.
- `search_videos` — Use when the user wants video content or clips. Presets `categories=["videos"]`; pass a descriptive `query` and optional `language`/`max_results`.
- `search_music` — Use when the user wants songs, artists, albums, or audio content. Presets `categories=["music"]`; pass a descriptive `query` and optional `language`/`max_results`.

### 1. `search`

Search the web using SearXNG. Returns search results, answers, suggestions, and infoboxes.

**Input**:

| Parameter    | Type     | Required | Description                                        |
|--------------|----------|----------|----------------------------------------------------|
| `query`      | string   | yes      | The search query                                   |
| `categories` | []string | no       | Active search categories (e.g. general, news, images, videos, files, social, music) |
| `language`   | string   | no       | Code of the language (e.g. en-US, de-DE, ru-RU)   |
| `page`       | int      | no       | Search page number (default: 1)                    |
| `time_range` | string   | no       | Time range: `day`, `month`, `year`                 |
| `safesearch` | int      | no       | Safe search filter: 0=off, 1=moderate, 2=strict    |
| `max_results` | uint64  | no       | Maximum number of results to return (nil = unlimited) |

**Output**:

| Field            | Type       | Description                                  |
|------------------|------------|----------------------------------------------|
| `query`          | string     | Original search query                        |
| `results`        | []object   | Search result items                          |
| `results[].title` | string    | Result title                                 |
| `results[].url`   | string    | Result URL                                   |
| `results[].content` | string  | Result snippet/content                       |
| `results[].engine` | string   | Search engine that provided this result      |
| `results[].category` | string | Result category                              |
| `results[].publishedDate` | string | Publication date (ISO 8601)           |
| `results[].formattedDate` | string  | Formatted date (e.g. "10 Jul 2026")          |
| `results[].img_src` | string  | Image source URL (for image results)         |
| `results[].source` | string   | Source domain                                |
| `answers`        | []string   | Direct answers (e.g. calculations)           |
| `suggestions`    | []string   | Search suggestions                           |
| `infoboxes`      | []object   | Infobox data                                 |
| `infoboxes[].id` | string    | Infobox identifier                           |
| `infoboxes[].url` | string   | Infobox source URL                           |
| `infoboxes[].content` | string | Infobox content                          |
| `infoboxes[].img_src` | string | Image source URL                         |
| `infoboxes[].engine` | string  | Engine that provided the infobox             |
| `infoboxes[].attributes` | []object | Infobox attributes (key/value pairs)    |
| `infoboxes[].attributes[].key` | string | Attribute name                       |
| `infoboxes[].attributes[].value` | string | Attribute value                     |
| `infoboxes[].urls` | []object   | Related URLs                                |
| `infoboxes[].urls[].title` | string | Link title                             |
| `infoboxes[].urls[].url` | string   | Link URL                               |
| `number_of_results` | int    | Total number of results                      |

### 2. `search_news`

Search for news. Convenience wrapper around `search` with presets: `categories=["news"]`, `time_range="day"`.

**Input**:

| Parameter    | Type     | Required | Description                                        |
|--------------|----------|----------|----------------------------------------------------|
| `query`      | string   | yes      | The search query                                   |
| `language`   | string   | no       | Code of the language (e.g. en-US, de-DE, ru-RU)   |
| `page`       | int      | no       | Search page number (default: 1)                    |
| `safesearch` | int      | no       | Safe search filter: 0=off, 1=moderate, 2=strict    |
| `max_results` | uint64  | no       | Maximum number of results to return (nil = unlimited) |

**Output**: Same as `search`.

---

### 3. `search_images`

Search for images. Convenience wrapper around `search` with presets: `categories=["images"]`.

**Input**:

| Parameter    | Type     | Required | Description                                        |
|--------------|----------|----------|----------------------------------------------------|
| `query`      | string   | yes      | The search query                                   |
| `language`   | string   | no       | Code of the language (e.g. en-US, de-DE, ru-RU)   |
| `page`       | int      | no       | Search page number (default: 1)                    |
| `safesearch` | int      | no       | Safe search filter: 0=off, 1=moderate, 2=strict    |
| `max_results` | uint64  | no       | Maximum number of results to return (nil = unlimited) |

**Output**: Same as `search`.

---

### 4. `search_videos`

Search for videos. Convenience wrapper around `search` with presets: `categories=["videos"]`.

**Input**:

| Parameter    | Type     | Required | Description                                        |
|--------------|----------|----------|----------------------------------------------------|
| `query`      | string   | yes      | The search query                                   |
| `language`   | string   | no       | Code of the language (e.g. en-US, de-DE, ru-RU)   |
| `page`       | int      | no       | Search page number (default: 1)                    |
| `safesearch` | int      | no       | Safe search filter: 0=off, 1=moderate, 2=strict    |
| `max_results` | uint64  | no       | Maximum number of results to return (nil = unlimited) |

**Output**: Same as `search`.

---

### 5. `search_music`

Search for music. Convenience wrapper around `search` with presets: `categories=["music"]`.

**Input**:

| Parameter    | Type     | Required | Description                                        |
|--------------|----------|----------|----------------------------------------------------|
| `query`      | string   | yes      | The search query                                   |
| `language`   | string   | no       | Code of the language (e.g. en-US, de-DE, ru-RU)   |
| `page`       | int      | no       | Search page number (default: 1)                    |
| `safesearch` | int      | no       | Safe search filter: 0=off, 1=moderate, 2=strict    |
| `max_results` | uint64  | no       | Maximum number of results to return (nil = unlimited) |

**Output**: Same as `search`.

---

## Logging (L02 / L01 / L06 / L08 / L09)

Logging is **mode-aware** — the output channel and whether logging is enabled at all depend on the launch mode, so the stdio JSON-RPC channel is never polluted by log output (N04).

### Enablement (L02)

A logger is enabled when:

- the mode is **`http`** (always enabled — HTTP deployments are expected to log), **or**
- an explicit **`LOG_LEVEL`** is provided (any mode).

A **stdio** deployment with `LOG_LEVEL` unset gets a silent, valid logger (drops all output at PanicLevel) so the MCP SDK still receives a non-nil logger.

### Output channel (L01)

| Mode | Output | Notes |
|------|--------|-------|
| `http` | **stdout** | Default level `info` (12-factor style) |
| `stdio` (enabled) | **file** (`LOG_FILENAME`, created with `0600`) | `LOG_FILENAME` empty → output discarded; never stdout |
| `stdio` (disabled) | none | Logging off |

`LOG_FORMAT=json` switches the formatter to JSON in any mode.

### Startup banner (B05 / L06)

On startup the server emits its banner as the opening log lines (B05/L06): the **very first line** follows the template `Starting {appName}/{appVersion} (commit: {commit}; built at {date}) ...`, followed by the annotation-redacted SearXNG URL (host visible, credentials hidden) and the build version, commit and date. This is emitted in both modes (in stdio it is written to the log file when logging is enabled).

### Transport-agnostic access log (L08)

Every `tools/call` emits one INFO-level access-log line regardless of transport (via `WrapAccessLog`, composed at registration time). The line carries:

- `tool` — the hardcoded tool name
- `args` — the sanitized, annotation-redacted and bounded (≤ 512 chars) serialized tool input
- `source` — the gateway-provided client IP (`X-Real-IP` / `X-Forwarded-For`, injected via `ClientIPMiddleware`) when a reverse proxy populates them, otherwise the transport label (`http`/`stdio`)
- `duration` — handler execution time
- `outcome` — `ok` or `error` (plus a sanitized `error` field on failure)

When the logger is not enabled at INFO level the wrapper is a no-op beyond a cheap level check, so a disabled logger costs nothing.

## Metrics & Observability (O01 / O04 / N32)

In **both** modes the server binds an internal observability listener on **`INTERNAL_ADDR`** (default `:8081`):

- **`GET /metrics`** — Prometheus metrics (Go runtime via `collectors.NewGoCollector()` plus custom MCP metrics). Served on the internal listener in both modes.
- **`GET /healthz`** — liveness probe returning `{"status":"ok"}`. In **stdio** mode it is served on the internal listener (there is no main HTTP listener); in **HTTP** mode it is served on the main HTTP listener (`LISTEN_ADDR`), bypassing all middleware.

The internal listener has **no built-in authentication** — restrict it to the network in production.

> **Deprecation:** the legacy `PROMETHEUS_METRICS_ADDR` env var is **deprecated**. It is honored only when `INTERNAL_ADDR` is unset; `INTERNAL_ADDR` wins whenever both are present.

Custom Prometheus metrics:

| Metric | Type | Labels | Description |
|--------|------|--------|-------------|
| `mcp_tool_requests_total` | Counter | `{tool, status_class}` | Per-tool request count (tool names are hardcoded at registration) |
| `mcp_tool_duration_seconds` | Histogram | `{tool}` | Per-tool request duration (DefBuckets: .005–10s) |
| `mcp_active_requests` | Gauge | — | Current in-flight requests |

## Middleware Chain

The six-layer HTTP middleware chain described below applies **only in `-mode http`**. The server applies these layers to every HTTP request before reaching the MCP Streamable HTTP handler, executed in this order (outermost first). In **stdio** mode there is no HTTP middleware and no rate limiting (the process is local and trusted). The search service is injected directly into tool handlers at registration time (via `RegisterToolsWithSource`), so no service-injection middleware is needed.

### 1. RecoveryMiddleware (`handlers/middleware.go`)

Catches panics in any downstream handler via `defer recover()`, logs the panic, and returns **500 Internal Server Error**.

### 2. MetricsMiddleware (`handlers/metrics.go`)

Tracks the number of in-flight requests using the `mcp_active_requests` Prometheus gauge.

Custom Prometheus metrics exposed on the metrics server:

| Metric | Type | Labels | Description |
|--------|------|--------|-------------|
| `mcp_tool_requests_total` | Counter | `{tool, status_class}` | Per-tool request count |
| `mcp_tool_duration_seconds` | Histogram | `{tool}` | Per-tool request duration (DefBuckets: .005–10s) |
| `mcp_active_requests` | Gauge | — | Current in-flight requests |

### 3. RateLimitMiddleware (`handlers/ratelimit.go`)

Implements two-tier token-bucket rate limiting using `golang.org/x/time/rate`:
- **Global limit** (default 100 rps) — prevents overall request flooding.
- **Per-client limit** (default 10 rps) — per-IP limiting.
- **Burst** — each limiter has a burst capacity of 2× its rate limit, allowing short traffic spikes.
- **Background eviction** — stale per-client limiters are evicted every 10 minutes (TTL: 30 min). The eviction goroutine is stopped during graceful shutdown via the returned stop function.

Returns **429 Too Many Requests** when the limit is exceeded.

### 4. BodyLimitMiddleware (`handlers/middleware.go`)

Limits the request body size to 1 MB using `http.MaxBytesReader`.

### 5. LoggingMiddleware (`handlers/middleware.go`)

Reads and buffers the request body to parse the JSON-RPC method name, validates batch size (max 100), and logs a single line at INFO level with the `mcp_log` prefix.

### 6. ClientIPMiddleware (`handlers/clientip.go`)

Injects the gateway-provided client IP (`X-Real-IP` / `X-Forwarded-For`) into the request context so the L08 access-log `source` records the real client. When no gateway header is present the context is left empty and `WrapAccessLog` falls back to the transport label.

## Error Handling

### HTTP Level (Middleware)

| Status | Cause | Source |
|--------|-------|--------|
| **429 Too Many Requests** | Request frequency exceeds rate limit | `RateLimitMiddleware` |
| **400 Bad Request** | Batch JSON-RPC request exceeds maximum size (100) | `LoggingMiddleware` |

### MCP Level (Tool Handlers)

| Scenario | MCP Error | Cause |
|----------|-----------|-------|
| Search failed | `isError: true` | SearXNG returns an error or is unavailable |
| Invalid parameters | `isError: true` | Missing required `query` parameter |

## Security Considerations

- The server has **no built-in authentication** (no OAuth2). In **HTTP mode** it should be deployed behind TLS and network-level access controls in production (read-only search proxy); in **stdio mode** it is an OS-local process whose authorization is inherited from the OS user/environment.
- Global (100 rps) and per-client (10 rps) rate limiting via `RateLimitMiddleware` — **HTTP mode only**.
- Batch JSON-RPC requests are limited to 100 items per batch to prevent amplification attacks — **HTTP mode only**.
- All log strings are sanitized — control characters are stripped to prevent log injection.
- Credentials in the SearXNG URL are redacted before logging via the annotation-driven redaction helper (`secret:"true"` on the config field — S02).
- HTTP redirects are disabled (`RedirectNoPolicy`).
- Response bodies from SearXNG are limited to 10 MB via `io.LimitReader`.
- **Prometheus metrics** are exposed on the internal listener (`INTERNAL_ADDR`, default `:8081`) with no built-in authentication — network-restrict in production.
- In stdio mode logs are never written to stdout (protecting the JSON-RPC channel); when file logging is enabled the file is created with `0600` permissions.

**Security-scanner findings policy (S5):**
- Findings from security scanners (**gosec**, **govulncheck**) are **fixed, never suppressed**.
- Only **point (line-level)** `//nolint` directives are permitted, and only when they are accompanied by a justification showing the data is already sanitized (e.g. a value passed through `SanitizeLog()` before being logged). Such findings are confirmed false positives.
- **Blanket suppression** (e.g. `//nolint` without a linter name, whole-file or whole-package `nolint` directives) is **prohibited**.

### LLM Security (OWASP Top 10)

**Indirect Prompt Injection (LLM01):**
- All search result fields (`Title`, `Content`, `URL`, `Answers`, `Suggestions`, `Infoboxes`) are sanitized before returning to the MCP client:
  - Control characters (0x00—0x1f, 0x7f) are stripped
  - Unicode bidi formatting characters (LRM, RLM, LRE, RLE, PDF, LRO, RLO, LRI, RLI, FSI, PDI) are removed
  - Tabs, newlines, and carriage returns are preserved for readability
- See `sanitizeOutput()` in `handlers/tools.go`.

**Insecure Output Handling (LLM02):**
- Result URLs are validated and restricted to `http` and `https` schemes only; `javascript:`, `data:`, `file:`, and other schemes are rejected
- Image source URLs allow only `http`, `https`, and `data` schemes
- See `sanitizeURL()` and `sanitizeImgSrc()` in `handlers/tools.go`.

**Model Denial of Service (LLM04):** (HTTP-mode protections; stdio is local and trusted)
- Request body limited to 1 MB (`BodyLimitMiddleware`)
- Response body from SearXNG limited to 10 MB
- Query length limited to 512 characters (`MaxQueryLength`)
- Page number limited to 100 (`MaxPageNumber`)
- Global (100 rps) and per-client (10 rps) rate limiting
- Batch request limit: 100 items
- HTTP write timeout: 60 seconds (default)

**Insecure Plugin Design (LLM07):**
- Search query input is validated for length and emptiness before processing
- Page number is validated against an upper bound

### Domain security audit (S14)

*Owner: security agent. This block is the S14 domain-specific audit, derived via the security-audit methodology and grounded in the mcp-searxng source (cmd/server, handlers, infrastructure/searxng).*

#### Trust boundaries & threat model

The server is a **Hybrid (M06) read-only search proxy**: stdio for a local trusted client, Streamable-HTTP for remote clients behind a TLS reverse proxy; **no auth** (operator-controlled exposure); forwards queries to a single configured SearXNG upstream.

| Trust zone | Crosses boundary | Trusted? |
|---|---|---|
| MCP client / model host | tool args (query, categories, language, page, time_range, safesearch) → server | stdio: trusted; HTTP: **untrusted** |
| Server process | sanitizes args/output, enforces limits | trusted |
| SearXNG upstream | server → HTTP `/search` (with `X-Request-ID`) | **semi-trusted** |
| SearXNG's aggregated engines | result content/URLs → server | **untrusted** (open-world, S07) |
| Internal observability listener (`INTERNAL_ADDR`) | `GET /metrics`, `/healthz`, pprof | network-restricted only |

**Threat model (STRIDE):** (a) *compromised/malicious HTTP model host* — batch amplification, oversized bodies, query flooding (DoS of the shared rate limiter / upstream), SSRF-shaped results; (b) *malicious SearXNG/engine response* — log injection via control/ANSI chars, hidden prompt-injection payloads via bidi overrides, `javascript:`/`ftp:` URLs returned to the model; (c) *network attacker on the internal listener* — reads request-rate/upstream telemetry if the listener leaks past its network boundary; (d) *credential leakage* — the SearXNG URL may embed a token; it must never reach logs.

#### Data-sensitivity classification → C-I-A

| Data class | Sensitivity | Confidentiality | Integrity | Availability |
|---|---|---|---|---|
| SearXNG base URL (may embed credentials) | **Secret** | annotation-driven redaction (`secret:"true"`, `RedactStruct`) at startup banner (main.go `logStartupBanner`); never log raw | — | — |
| Search queries | **Restricted** | sanitized in access log (redactArgs); not PII-logged | validate types (S08) | — |
| Result URLs/content (engines) | **Public/untrusted** | treat as untrusted (S07) | sanitize URL scheme + strip control/bidi chars | — |
| Metrics (`INTERNAL_ADDR`) | **Restricted** | network-restrict listener; no auth → keep off public net | — | observability must stay up |

All classes: no persistence; nothing encrypted at rest (X04 N/A — stateless).

#### Domain-specific attack vectors

| Vector | Impact | Requirement / mitigation |
|---|---|---|
| SSRF / URL injection in results | model given `javascript:`/`ftp:`/internal URLs | `sanitizeURL` allows only `http/https` (tools.go:196); `sanitizeImgSrc` allows `http/https/data` (tools.go:225) |
| Upstream open redirect / credential forwarding | resty follows a redirect to attacker host | `RedirectNoPolicy()` disables redirects (main.go:161) |
| Log injection / control chars / ANSI in returned content | forged log lines, terminal escape attacks | `SanitizeLog` strips control+bidi chars (middleware.go:123); `sanitizeOutput` strips C0/bidi (tools.go:169) |
| Indirect prompt injection via result content | hidden payload spoofing tool output to model | `sanitizeOutput` removes bidi overrides (LRM/RLM/LRE/RLE/PDF/LRO/RLO); structured untrusted output (S07) |
| DoS: batch amplification / oversized body / flooding | memory/CPU exhaustion, upstream starvation | `checkBatchSize` cap = 100 (middleware.go:45); `BodyLimitMiddleware` via `MaxBytesReader`; 10 MB response cap (client.go:26); 2-tier global+per-client token-bucket rate limiter (ratelimit.go:96) → 429 |
| Credential leakage in logs | SearXNG token in startup banner/access log | annotation-driven redaction (`RedactStruct`/`RedactValue`) + `SanitizeLog`; access log uses annotation-redacted args; no-secrets-in-logs (L05) |
| Metrics endpoint exposure | attacker reads request/upstream telemetry | `INTERNAL_ADDR` is a separate listener with **no auth** — MUST be network-restricted (loopback/firewall); not exposed via reverse proxy |
| Auditability | no cross-system tracing | `request_id` forwarded as `X-Request-ID` (client.go:151); correlated access log (L09/L08) |

#### Filled auditor checklist (S01–S14)

| Criterion | Verdict | Note |
|---|---|---|
| S01 TLS | PASS | TLS terminated at reverse proxy (HTTP mode); stdio local |
| S02 Secret redaction | **PASS** | annotation-based (`secret:"true"` struct tags) via a single `RedactStruct`/`RedactValue` helper; URL userinfo masked while host stays visible; `RedactURL` kept as a defensive free-text complement |
| S03 Input validation | PASS | typed params + sanitizers (S08) |
| S04 Filesystem | N/A | no filesystem access |
| S05 — | PASS | see S01/S02 logging controls |
| S06 — | N/A | no state/persistence |
| S07 Untrusted output | PASS | sanitizeOutput/sanitizeURL on all result fields |
| S08 Injection validation | PASS | scheme allowlist, batch/body caps |
| S09 — | PASS | no shell/SQL surface |
| S10 Least privilege | PASS | read-only proxy, no mutating tools |
| S11 SSRF | PASS | scheme allowlist + redirect disabled |
| S12 HITL/destructive | N/A | no mutating/destructive ops |
| S13 Supply chain | N/A | covered by CI govulncheck + gosec (AGENTS.md S5/C02) |
| **S14** | **PASS** | this block present → N38 satisfied |

## Development

### Prerequisites

- Go 1.27.5
- golangci-lint (for linting)
- goreleaser (for building/releasing)
- gremlins (for mutation testing, optional)

### Building

```bash
# Quick build
go build -o mcp-searxng ./cmd/server

# Release build using goreleaser
goreleaser build --snapshot --clean

# Build and push Docker image
docker buildx build --platform linux/amd64,linux/arm64 \
  -t ghcr.io/teran/mcp-searxng:latest --push .
```

### Development Workflow (TDD)

This project follows **test-driven development (TDD)** — tests are written before the implementation:

1. `@qa` writes the tests first in an **isolated context**, confirming they fail (**red**).
2. `@developer` implements the functionality in an **isolated context**, driving the tests to pass (**green**).
3. Every fix and feature is done TDD-style: write a failing test, then make it pass.

### Quality gates (CI pipeline)

Every commit on any branch is checked by:

1. **golangci-lint** — static analysis with `gosec` enabled.
2. **gosec (standalone)** — SAST via `gosec -quiet ./...` (v2.30.0, compatible with Go 1.27.5).
3. **govulncheck** — vulnerability scan of the dependency graph; any finding fails the build and must be fixed (see the S5 policy in Security Considerations).
4. **go test** — unit tests with coverage profile.
5. **Coverage gate** — total test coverage must be at least **95%**; the CI fails the build if the total falls below this threshold (checked via `go tool cover` after tests).
6. **gremlins unleash** — mutation testing as a **hard gate**: the build fails if mutation efficacy or mutant coverage drop below **80%** (C02/C08GO).

### Linting

```bash
golangci-lint run ./...
```

### Running tests

Run tests with the race detector enabled:

```bash
go test -race -count=1 ./...
```

### Test coverage

The CI enforces a minimum **95% total coverage** gate and fails the build when the total is below 95%. To check coverage locally:

```bash
go test -race -coverprofile=coverage.out -count=1 ./...
go tool cover -func=coverage.out
go tool cover -func=coverage.out | grep '^total:' | awk '{print $3}'  # coverage percentage
```

### Mutation testing (gremlins)

```bash
go install github.com/go-gremlins/gremlins/cmd/gremlins@latest
gremlins unleash handlers application infrastructure/searxng config
```

### Adding a new tool

1. Define input/output types in `handlers/tools.go`
2. Write the handler factory function in `handlers/tools.go`
3. Register the tool via `RegisterToolsWithSource()` in `handlers/registration.go` (pass the search service explicitly and the transport `source` label)
4. If a new domain entity is needed, define it in `domain/` and add a repository interface
5. If a new service or dependency is needed, wire it in `Run()` (`cmd/server/main.go`) and pass it to `RegisterTools`

### Dependency Management

Dependencies are updated automatically via [Dependabot](https://docs.github.com/code-security/dependabot) (`.github/dependabot.yml`):
- Go module dependencies — checked weekly
- Dockerfile base stages (`alpine:latest` as the CA-certificate source; the final image is `FROM scratch`, built from the goreleaser binary — no Go runtime in the image) — checked weekly
- GitHub Actions — checked weekly
