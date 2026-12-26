# SentioGate

> Hosted OpenAI-compatible LLM router that uses the customer's own provider keys (BYOK) at 0% token markup, with automatic model selection, fallback, and context compression/cache.

**[Official Website](https://sentiogate.app)** · **[Pricing](https://sentiogate.app/pricing)** · **[Docs](https://sentiogate.app/docs)** · **[API Endpoint](https://api.sentiogate.app/v1)**

---

## Quick Facts | 基本信息

| Field | Value |
|-------|-------|
| **Founded** | 2026 |
| **Base Region** | Global |
| **Target Users** | Developers |
| **Site Language** | EN |
| **API Compatible With** | Both (OpenAI-compatible chat completions, and Anthropic-compatible /v1/messages) |
| **Claude Code Support** | ✅ (docs describe /v1/messages for Claude Code and Anthropic SDKs) |
| **Last Verified** | 2026-12-26 |

## Pricing | 定价

SentioGate does not resell tokens. Providers bill the customer's own API keys directly at the provider's list price, with 0% token markup.

| Item | Price |
|------|-------|
| Token markup | 0% |
| Platform fee during free beta | $0. Free beta ends 14 Jan 2027 |
| Platform fee after beta | $9/month flat |
| Eligible beta users | $5/month for the first 3 months, if at least 50 billed calls and BYOK |

Per-model list prices used for routing and cost estimates are published by the API (GET /pricing and GET /pricing/models, documented at https://sentiogate.app/docs). Official pricing page: https://sentiogate.app/pricing.

## Supported Models | 支持模型

Customers route to the providers whose keys they add. Docs name OpenAI, Anthropic, Gemini, Groq, Mistral, DeepSeek, xAI, and OpenRouter, plus a customer's own HTTPS vLLM/Ollama endpoint.

## Payment Methods | 支付方式

- Providers bill the customer's own provider accounts.
- Platform plan after the beta is a flat monthly fee. The pricing page currently labels paid plans "coming soon".

## Features | 特色功能

- One OpenAI-compatible endpoint: https://api.sentiogate.app/v1
- BYOK at 0% token markup
- Automatic model selection with model "auto"
- Automatic fallback to another model if one fails
- Context compression/cache for long conversations

## Pros & Cons | 优缺点

Leave scores and reviews for maintainers. Do not add user reviews.

## Changelog | 更新日志

- `2026-12-26` — Initial entry

---

**Conflict of interest disclosure** | **利益相关声明**: Submitted by the SentioGate team. SentioGate is built by Appwizards Software Solutions LLP. This is an operator-affiliated submission.
