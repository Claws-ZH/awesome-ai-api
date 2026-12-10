# Lumda AI

> Multi-provider gateway covering Claude / GPT / Gemini / Kimi / DeepSeek / GLM behind one key, with three native API protocols (OpenAI, Anthropic, OpenAI Responses) and transparent per-model pricing exposed via the public `/api/v1/models` endpoint.

**[lumdatech.com](https://www.lumdatech.com)** · **[API: api.lumdatech.com](https://api.lumdatech.com/api/v1/models)** · **[Models & pricing (JSON)](https://api.lumdatech.com/api/v1/models)**

---

## Quick Facts

| Field | Value |
| ------- | ------- |
| **Founded** | 2025-11 |
| **Base Region** | Singapore (ingress) / Global upstream |
| **Target Users** | Individual developers, small teams, Claude Code / Codex users |
| **Site Language** | Chinese (primary), EN docs |
| **API Compatible With** | OpenAI + Anthropic + OpenAI Responses |
| **Claude Code Support** | ✅ |
| **Last Verified** | 2026-12-04 |

## Pricing

Live and machine-readable — the public endpoint `GET https://api.lumdatech.com/api/v1/models` requires **no authentication** and returns every model with `input` / `output` / `cacheRead` / `cacheWrite` prices in USD per 1M tokens. No hidden tiers, no "contact us for pricing".

Sample (2026-12-04, USD per 1M tokens):

| Model | Input | Output | Cache read | Cache write |
| ------- | ------- | -------- | ----------- | ------------- |
| claude-haiku-5-5 | 0.098 | 0.49 | 0.0098 | 0.1225 |
| claude-sonnet-5-5 | 1.96 | 9.8 | 0.196 | 2.45 |
| claude-opus-5-5 | 3.92 | 19.6 | 0.196 | 4.9 |
| deepseek-flash | 0.5 | 2.0 | 0.01 | 0.5 |

Cache read is billed at roughly 2–10% of the input price depending on model. Prices are re-verified by hand and updated in place; the JSON is the single source of truth so third-party checks can diff it over time.

## Supported Models

19 models across six vendors at time of writing:

- **Anthropic**: claude-opus-5-5, claude-sonnet-5-5, claude-haiku-5-5, claude-fable-5-2
- **OpenAI**: GPT-5 family
- **Google**: Gemini 3 family
- **Moonshot**: Kimi K3 series
- **DeepSeek**: deepseek-v4-pro, deepseek-flash
- **Zhipu**: GLM series

Text and tool-calling are supported across the board. Video / image generation models (Kling, Seedream, Wan) are on the roadmap — note that the current `/api/v1/models` schema only carries four price fields per model (`input` / `output` / `cacheRead` / `cacheWrite`) and therefore cannot express per-image or per-second billing; a separate `billing` descriptor will be added before those go live.

## Payment Methods

- 💳 Alipay
- 💳 WeChat Pay
- 💳 Card (via processor)

## Features

- **Three protocols on one key** — `POST /api/v1/chat/completions` (OpenAI), `POST /api/v1/responses` (OpenAI Responses), and `POST /v1/messages` (Anthropic native). Same key, same billing.
- **Public, unauthenticated model catalog** with prices — `GET /api/v1/models` returns 200 without a key, so anyone can verify pricing without signing up.
- **Prompt-cache aware billing** — `cache_read_input_tokens` and `cache_creation_input_tokens` are returned per request and billed at their own rates.
- **Streaming usage** — supports `stream_options: {include_usage: true}` so token counts come back on the final SSE chunk.
- **Per-account concurrency limit of 4** — enforced, returns HTTP 429 with a clear message rather than silently queueing.

## Pros & Cons

**Pros**
- Pricing is genuinely machine-verifiable — the models endpoint is open and returns structured prices, not marketing copy
- Anthropic-native `/v1/messages` means Claude Code works without a translation shim
- Cache billing is broken out per request instead of being folded into a lump rate
- Six vendors behind one key, so switching models is a string change

**Cons**
- Ingress is a single Singapore node (IT7 Networks / AS5605 range) — CN users see roughly 0.9 s TLS handshake and ~1.8 s to first byte on a static call. No CN-optimized route yet.
- No `cost` or `balance` fields in responses; clients must multiply returned token counts by the published unit price to reconcile spend
- No public status page or uptime history yet
- Catalog is 19 models — narrower than large aggregators, deliberately

## Review Score

| Dimension | Score (/10) | Note |
| ----------- | ------------- | ------ |
| Price | 9.0 | Sonnet at $1.96/$9.80 vs $3/$15 official; cache read ~2% of input |
| Latency | 6.5 | ~900 ms TLS + ~1.8 s TTFB from CN; no CN-optimized ingress |
| Stability | 7.5 | Newer operator; no independent uptime data yet |
| Model Coverage | 7.0 | 19 models, six vendors — quality over breadth |
| Support | 8.0 | Direct channel to operator |
| Payment UX | 9.0 | Alipay / WeChat native for CN users |
| **Overall** | **7.8** | Scores are provisional pending third-party uptime data |

## Benchmark Data

Last run: 2026-12-04 (single-run spot check from a CN residential connection, not a sustained benchmark)

| Check | Result |
| ------- | -------- |
| `GET /api/v1/models` | 200, no auth, ~1.85 s total |
| `POST /api/v1/chat/completions` | 200, OpenAI-compatible response |
| `POST /api/v1/responses` | 200 |
| `POST /v1/messages` | 200, Anthropic-native response |
| Concurrency (8 parallel) | 4 succeeded, 4 × HTTP 429 — limit is 4/account |
| Prompt cache | cache_creation=1632 first call, cache_read=1632 on repeat |

These are operator-run checks. They are reproducible in about a minute with curl and are not intended to substitute for the repo's daily probe.

## User Reviews

*None yet — this is a self-submitted entry. Community reviews welcome via PR.*

## Changelog

- `2026-12-04` — Initial entry (draft, self-submitted by operator)

---

**Conflict of interest disclosure**: I operate Lumda AI. This entry is self-submitted per CONTRIBUTING ("Gateway operators may contribute to their own entry but must disclose affiliation"). Scores above were assigned by me and should be treated as claims to be independently verified, not neutral ratings — the maintainers may adjust or overturn them.
