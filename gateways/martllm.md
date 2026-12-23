# MartLLM

> Paid market of text, image, video, music and speech models, quoted per request before it runs.

**[Official Website](https://martllm.com)** · **[Pricing](https://martllm.com/llm-api-pricing)** · **[Docs](https://martllm.com/docs/openai-sdk)**

---

## Quick Facts

| Field | Value |
|-------|-------|
| **Founded** | 2026-10 |
| **Base Region** | Global (Delaware company, billed in USD) |
| **Target Users** | Developers, agents |
| **Site Language** | EN |
| **API Compatible With** | OpenAI (`/chat/completions`, `/v1/models`) and Anthropic (`/v1/messages`) |
| **Claude Code Support** | ✅ via `npx martllm init` |
| **Last Verified** | 2026-12-23 |

## Pricing

*Prices in USD per 1M tokens, as returned by `https://api.martllm.com/v1/models` on 2026-12-23. This is a prepaid marketplace of offers, so the effective rate moves with the active offer set; the figure quoted per request is the ceiling for that request, not this table.*

| Model | Input | Output | Official | Diff |
|-------|-------|--------|----------|------|
| GPT-5 | $1.09 | $8.75 | $1.25 / $10.00 | -12% |
| Claude Sonnet 4.6 (thinking) | $3.21 | $16.03 | $3.00 / $15.00 | +7% |
| Gemini 3.6 Flash | $0.04 | $0.18 | $0.75 / $3.75 | -95% (offer) |

Card top-up is 5.5% + $0.50, dropping to 1.9% + $0.50 at higher ranks. MartLLM takes no fee on requests, and failed jobs are not charged. There is no free tier.

Note the Sonnet row is above list: market price moves both ways per model, which is the difference from a fixed-markup relay.

## Supported Models

- **OpenAI**: GPT-5 family, o-series
- **Anthropic**: Claude Sonnet/Opus/Haiku (4.5, 4.6)
- **Google**: Gemini 3 / 3.1 Pro, 3.6 Flash
- **DeepSeek**: V3/V4, R1
- **Others**: Grok, Qwen, Mistral, Llama; plus image, video, music and speech models as MCP tools

Their `/v1/models` returned 345 entries, 48 of which are media tools on the MCP server.

## Payment Methods

- 💳 Credit card (prepaid credit from $5)

No Alipay, WeChat or crypto at last check.

## Features

- Quote call returns the hard maximum cost of one concrete request; the call runs inside that ceiling, so a retry loop cannot outrun its budget
- One OpenAI-shaped API and a hosted MCP server (`https://api.martllm.com/mcp/connect`, OAuth 2.1)
- `npx martllm init` configures Claude Code, Codex and OpenCode
- Keyless tool inspection at `https://api.martllm.com/mcp/public` (`initialize`, `tools_list`)

## Pros & Cons

**Pros**
- Per-request cost ceiling, the reason it is not just another OpenAI proxy
- Media models (image, video, music, speech) behind the same key as chat
- Failed jobs cost nothing

**Cons**
- No free tier; a card is needed before a real call
- Prepaid and card-only rules out crypto and CN payment rails
- Per-key spend limits, but attribution is account-scoped: two agents on one key are not distinguishable
- Young (domain and repo both 2026-10)

## Review Score

Scores are this entry's own assessment, not the auto-probe.

| Dimension | Score (/10) | Note |
|-----------|-------------|------|
| **Price** | 6.0 | Cheap on Flash, above list on Sonnet |
| **Latency** | 6.0 | 224 ms to first byte on the probe |
| **Stability** | 6.0 | No 30-day window yet |
| **Model Coverage** | 8.0 | Broad, including media |
| **Support** | 5.0 | Docs only |
| **Payment UX** | 4.0 | Card only, prepaid |
| **Overall** | **6.0** | |

## Benchmark Data

Last run: not in the project's uptime snapshots yet.

| Model | TTFT (ms) | Tokens/sec | Uptime |
|-------|-----------|-----------|--------|
| — | — | — | — |

## User Reviews

- No community threads yet; the repo is 8 weeks old.

## Changelog

- `2026-12-23` — Initial entry

---

**Conflict of interest disclosure**: vendor submission. This entry was written by the MartLLM team account `al-global-tech`.
