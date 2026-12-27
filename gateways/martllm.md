# MartLLM

> Marketplace of third-party model sellers behind one OpenAI-compatible API; prices are live routed rates, not maker list prices.

**[Official Website](https://martllm.com)** · **[Pricing](https://martllm.com/llm-api-pricing)** · **[Docs](https://martllm.com/docs)**

---

## Quick Facts

| Field | Value |
|-------|-------|
| **Founded** | not stated publicly |
| **Base Region** | not stated publicly |
| **Target Users** | Developers |
| **Site Language** | English |
| **API Compatible With** | OpenAI-compatible (`api.martllm.com/v1`, model list at `/v1/models`) |
| **Claude Code Support** | not verified here |
| **Last Verified** | 2026-12-27 |

## Pricing

*Live per-model rates read from `https://api.martllm.com/v1/models/<id>` on 2026-12-27; USD per 1M tokens. Rates move, so re-read before quoting.*

| Model | Input | Output | Official list | Diff |
|-------|-------|--------|---------------|------|
| DeepSeek V4.1 Flash | $0.004278 | $0.015886 | $0.30 / $1.20 | about -99% |
| Gemini 3.8 Flash | $0.068905 | $0.344525 | $0.75 / $3.75 | about -91% |
| GLM-5.3 | $0.11375 | $0.4375 | $1.40 / $4.40 | about -92% |
| Kimi K3.2 Flash | $0.168711 | $0.674845 | $0.30 / $1.20 | about -44% |
| GPT-6.3 Astra | $1.00 | $5.00 | $8.00 / $40.00 | about -88% |

The catalogue lists 387 models. No monthly minimum is stated on the pricing page.

## Supported Models

- **OpenAI**: GPT-6.3 Astra, GPT-6.2 Sol, GPT-6.1 Terra, GPT-5.x family
- **Google**: Gemini 4 Argon/Carbon/Hydrogen/Neon, Gemini 3.8 Flash, Gemini 3.6 Flash
- **Z.ai**: GLM-5.4, GLM-5.3, GLM-5.3 Flash
- **Moonshot**: Kimi K3.2 Flash, Kimi K2.6
- **DeepSeek**: V4.1 Flash, V4 Pro, V4 Flash
- **Qwen / MiniMax / Mistral / xAI / Tencent**: Qwen4 Max, Qwen3.8 Max, MiniMax M4, Mistral Large 4, Grok 4.7, HY4.1 Flash
- **Others**: Thinking Machines Inkling family

## Payment Methods

- Not stated on the public pricing page at verification time

## Features

- One API key for models from multiple third-party sellers
- Live per-model pricing endpoint (`/v1/models`) with maker list price alongside the routed price
- Embedding models alongside chat models (text-embedding-3-large, text-embedding-3-small, gemini-embedding-001)

## Pros & Cons

**Pros**
- Routed prices for popular models sit well below the maker list price
- Public model catalogue with prices, no login needed to read

**Cons**
- Rates change during the day (observed same-day moves on Gemini 3.8 Flash and GPT-6.3 Astra)
- Free tier and payment methods not documented publicly at verification time

## Review Score

Not scored here; this entry was submitted by the operator and the fields above are limited to what could be verified.
