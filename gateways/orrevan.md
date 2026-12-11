# Orrevan

> Pay-as-you-go OpenAI-compatible API (plus web chat and a terminal coding-agent CLI) for uncensored and abliterated open-weight-family models.

**[Official Website](https://orrevan.com)** · **[Pricing / models (JSON)](https://orrevan.com/api/v1/models)** · **[Docs / Setup](https://orrevan.com/setup)** · **[Status](https://orrevan.com/status)** · **[Terms](https://orrevan.com/terms)** · **[Privacy](https://orrevan.com/privacy)**

---

## Quick Facts | 基本信息

| Field | Value |
|-------|-------|
| **Founded** | 2026-11 (domain registered 2026-11-04) |
| **Base Region** | EU (operator: EndeGroup OÜ, Estonia) |
| **Target Users** | Developers, roleplay-frontend users (SillyTavern, etc.) |
| **Site Language** | EN / DE |
| **API Compatible With** | OpenAI (base URL `https://orrevan.com/api/v1`) |
| **Claude Code Support** | ❌ (no Claude models offered) |
| **Last Verified** | 2026-12-11 |

## Pricing | 定价

*Prices in USD per 1M tokens, read from the public endpoint https://orrevan.com/api/v1/models on 2026-12-11. These are not resold frontier models, so there is no official price to compare against.*

| Model | Input | Output | Official | Diff |
|-------|-------|--------|----------|------|
| Abliterated Model (`orrevan/abliterated-model`) | $1.5 | $4.5 | n/a | n/a |
| DeepSeek V4.1 Flash Uncensored (`orrevan/deepseek-v4.1-flash-unc`) | $0.6 | $2.1 | n/a | n/a |
| GLM 5.3 Flash Uncensored (`orrevan/glm53-flash-unc`) | $0.2143 | $1 | n/a | n/a |
| MiMo V2.6 Flash Uncensored (`orrevan/mimo-v26-flash-unc`) | $0.6936 | $2.2498 | n/a | n/a |
| Qwen3.8 27B Obliterated (`orrevan/qwen38-obl`) | $0.315 | $2.205 | n/a | n/a |
| Qwen3.8 27B Uncensored (`orrevan/qwen38-unc`) | $0.733 | $3.255 | n/a | n/a |
| MiMo V2.6 Flash Abliterated (`orrevan/mimo-v26-flash-abl`) | $0.75 | $2.25 | n/a | n/a |
| Qwen4 35B Uncensored Fast (`orrevan/qwen4-35b-unc`) | $0.2444 | $1.4785 | n/a | n/a |
| Kimi K3.1 Pro Abliterated (`orrevan/kimi-k3.1-pro-abl`) | $4.5 | $12 | n/a | n/a |
| GLM 5.3 Abliterated (`orrevan/glm53-abl`) | $2.25 | $4.5 | n/a | n/a |

Pay-as-you-go per token, no subscription required. $0.10 trial credit after email confirmation, top-ups from $2. Optional monthly plans exist. A typical ~4k-token roleplay turn on DeepSeek V4.1 Flash Uncensored costs about $0.003. Cached-input prices are listed in the JSON endpoint.

## Supported Models | 支持模型

- **DeepSeek-based**: DeepSeek V4.1 Flash Uncensored (default, 1M context)
- **Kimi-based**: Kimi K3.1 Pro Abliterated
- **GLM-based**: GLM 5.3 Flash Uncensored, GLM 5.3 Abliterated
- **Qwen-based**: Qwen4 35B Uncensored Fast (1M context), Qwen3.8 27B Uncensored, Qwen3.8 27B Obliterated
- **MiMo-based**: MiMo V2.6 Flash Uncensored, MiMo V2.6 Flash Abliterated
- **Other**: Abliterated Model

No OpenAI, Anthropic or Google models are offered. Not every model is equally unfiltered. Inference is processed by third-party providers. Names come from the live model list; check the endpoint above for current availability.

## Features | 特色功能

- OpenAI-compatible chat-completions API; setup guide for SillyTavern and similar frontends at https://orrevan.com/setup
- Terminal coding agent CLI (`npm i -g orrevan`): https://orrevan.com/cli
- Web chat; saved chats are encrypted at rest with optional 30-day auto-delete
- Public read-only MCP server with model and price data: https://orrevan.com/api/mcp
- Privacy: no training on user data; API request content is not stored by Orrevan

## Pros & Cons | 优缺点

**Pros | 优势**
- Public, machine-readable per-model price list
- Pay-as-you-go with no subscription required
- Public status page and published terms / privacy policy

**Cons | 劣势**
- New operator (about 5 weeks old at the time of writing); little long-term track record
- Not every model is equally unfiltered
- No Claude / GPT / Gemini models

## User Reviews | 用户评价

*To be populated — please submit links to discussions via PR.*

## Changelog | 更新日志

- `2026-12-11` — Initial entry

---

**Conflict of interest disclosure** | **利益相关声明**: This entry was submitted by Orrevan's developer. Review scores and benchmark sections of the template are intentionally left out rather than self-assessed.
