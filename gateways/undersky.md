# UnderSky

> Pay-as-you-go LLM API gateway with OpenAI-compatible, Anthropic Messages and Gemini native endpoints across Claude, GPT, Gemini and DeepSeek models.

**[Official Website](https://undersky.ai)** · **[Pricing](https://undersky.ai/en/pricing)** · **[Docs](https://undersky.ai/en/docs)** · **[Status](https://undersky.ai/en/status)** · **[Models & prices (JSON)](https://api.undersky.ai/v1/models)**

---

## Quick Facts | 基本信息

| Field | Value |
|-------|-------|
| **Founded** | Domain `undersky.ai` registered 2025-03-30 (public RDAP) |
| **Base Region** | Not disclosed |
| **Target Users** | Developers |
| **Site Language** | Both (EN / ZH) |
| **API Compatible With** | OpenAI, Anthropic, Gemini native |
| **Claude Code Support** | ✅ (Anthropic Messages at `POST https://api.undersky.ai/v1/messages`) |
| **Last Verified** | 2026-12-13 |

## Pricing | 定价

*Prices in USD per 1M tokens, read from the public endpoint https://api.undersky.ai/v1/models (no key needed) on 2026-12-13. Prices are in USD; the site displays CNY at a fixed ¥7 = $1.*

| Model | Input | Cached input | Output |
|-------|-------|--------------|--------|
| claude-opus-5-5 | $1.285714 | $0.128571 | $6.285714 |
| claude-sonnet-5-5 | $0.642857 | $0.064286 | $3.142857 |
| claude-fable-5-2 | $2.571429 | $0.128571 | $12.571429 |
| gpt-6.2-sol | $0.142857 | $0.007143 | $0.714286 |
| gpt-6.2-astra | $0.571429 | $0.028571 | $2.857143 |
| gpt-6-luna | $0.1 | $0.01 | $0.5 |
| gemini-4-neon | $0.535714 | $0.053571 | $2.678571 |
| gemini-3.1-pro-preview | $0.357143 | $0.035714 | $2.142857 |
| deepseek-v4-pro | $0.9 | $0.03 | $2.7 |
| deepseek-v4.1-flash | $0.2 | $0.004 | $0.8 |

Off-peak: DeepSeek V4 / V4.1 and Gemini models are billed at 0.5x outside Beijing-time workday peaks (09:00–12:00 and 14:00–18:00 on CN workdays), i.e. during lunch break, nights, weekends and holidays. The table shows peak prices. Prices change; the endpoint above is authoritative.

## Supported Models | 支持模型

- **OpenAI**: gpt-6.2-sol, gpt-6.2-astra, gpt-6-luna, text-embedding-3-small/large, text-embedding-ada-002, image models
- **Anthropic**: claude-opus-5-5, claude-sonnet-5-5, claude-fable-5-2
- **Google**: gemini-4-neon / carbon / hydrogen / argon, gemini-3.1-pro-preview, gemini-3.5 / 3.6 / 3.7 / 3.8-flash
- **DeepSeek**: deepseek-v4-pro, deepseek-v4.1-flash (plus cyber / uncensored variants)
- **Others**: auto

## Payment Methods | 支付方式

- 💳 Credit card (Stripe)
- 💳 Alipay / WeChat Pay

## Features | 特色功能

- OpenAI-compatible base URL `https://api.undersky.ai/v1` (chat/completions, responses, embeddings, images, audio)
- Anthropic Messages `POST https://api.undersky.ai/v1/messages`
- Gemini native `https://api.undersky.ai/v1beta/models/{model}:generateContent`
- Public model list with per-model prices, no key required: `GET https://api.undersky.ai/v1/models`
- Public status page: https://undersky.ai/en/status
- Sign in with GitHub, Google or LINUX DO

## Review Score | 评分

*Left blank on purpose: this entry is operator-submitted, so scores are for maintainer probes.*

## Changelog | 更新日志

- `2026-12-13` — Initial entry

---

**Conflict of interest disclosure** | **利益相关声明**: Submitted by the operator of UnderSky. No uptime, benchmark or score is claimed here.
