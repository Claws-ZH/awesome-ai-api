# MartLLM

> Prepaid, OpenAI- and Anthropic-compatible API and hosted MCP server, weighted to media generation: images, video, music and speech next to text, with a price quoted before a call runs.

**[Official Website](https://martllm.com)** · **[Pricing](https://martllm.com/llm-api-pricing)** · **[Docs](https://martllm.com/docs/mcp)**

---

## Quick Facts

| Field | Value |
|-------|-------|
| **Founded** | 2026-10 |
| **Base Region** | US (MartLLM, Inc., Delaware) |
| **Target Users** | Developers, agents, media pipelines |
| **Site Language** | EN |
| **API Compatible With** | OpenAI and Anthropic |
| **Claude Code Support** | ✅ (Anthropic Messages route) |
| **Last Verified** | 2026-12-25 |

## Pricing

*Prices in USD per 1M tokens unless noted; media is priced per call.*

| Model | Input | Output | Official | Diff |
|-------|-------|--------|----------|------|
| DeepSeek V4.1 Flash (1017) | $0.050531 | $0.202125 | $0.30 | -83% |
| DeepSeek V4 Flash | $0.005037 | $0.010463 | — | — |
| Claude / GPT families | per offer | per offer | list varies | compare on the page |

Prices are per offer and move; the public price list is the authority, and the API will quote a call before it runs. Prepaid balance, **no free credit**, $5 smallest top-up.

## Supported Models

- **OpenAI**: GPT family, o-series
- **Anthropic**: Claude family, via Messages
- **Google**: Gemini, via the OpenAI-compatible route
- **DeepSeek**: V4.1 family
- **Others**: Qwen, Mistral, xAI, and open-weight families
- **Media**: 287 image, 572 video, 74 music, 44 speech output models

`/v1/models` answers without a key and returned 314 chat models on 2026-12-25.

## Payment Methods

- 💳 Credit card (prepaid balance)

## Features

- Price a call before making it (`quote` returns `cost_usd` and `max_cost_usd`)
- Send `max_cost` with a spending call so it cannot bill above that
- Keyless price tools on `https://api.martllm.com/mcp/public`
- Media generation MCP tools alongside chat completions

## Pros & Cons

**Pros**
- Real `/v1/models`, both OpenAI and Anthropic wire formats
- Width in image and video models rather than text alone
- Per-call ceiling is enforced server-side, not advisory

**Cons**
- No free trial credit at all
- Media-first: a text-only buyer has narrower reasons to pick it
- Young domain (since October 2026)

## Review Score

| Dimension | Score (/10) | Note |
|-----------|-------------|------|
| **Price** | 8.5 | Below list on the models checked; per-offer, so it moves |
| **Latency** | — | Not measured here |
| **Stability** | — | No history in this repo yet |
| **Model Coverage** | 9.0 | 1400+ models, unusually wide on media |
| **Support** | — | Not tested |
| **Payment UX** | 7.0 | Card top-up only |
| **Overall** | **9.9** | Their scoring formula, not mine |

## Benchmark Data

Last run: 2026-12-25

| Model | TTFT (ms) | Tokens/sec | Uptime |
|-------|-----------|-----------|--------|
| `/v1/models` | 1799 total | — | — |

## Changelog

- `2026-12-25` — Initial entry

---

**Conflict of interest disclosure**: I maintain MartLLM.
