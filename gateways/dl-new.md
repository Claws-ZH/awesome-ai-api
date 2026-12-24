# dl.new

> Flat-rate router for coding agents: one key and a fixed weekly token allowance on open models (DeepSeek V4.1 Flash, Kimi K3.1, Hy4 Flash, GLM 5.3 Flash), inside Claude Code, Codex, OpenCode, Cline, Zed or any OpenAI/Anthropic SDK.

**[dl.new](https://dl.new)** · **[Pricing](https://dl.new/pricing)** · **[Docs](https://dl.new/docs)**

---

## Quick Facts | 基本信息

| Field | Value |
|-------|-------|
| **Founded** | 2026-11 |
| **Base Region** | Global (Directionally Local Inc., US) |
| **Target Users** | Developers using coding agents |
| **Site Language** | EN |
| **API Compatible With** | Both (OpenAI-style `https://api.dl.new/v1`, Anthropic-style `https://api.dl.new/anthropic`) |
| **Claude Code Support** | ✅ (`curl -fsSL https://dl.new \| sh`, then `dl claude`) |
| **Last Verified** | 2026-12-23 |

## Pricing | 定价

*Flat monthly plans, not per-token. Each plan has one weekly token budget (real tokens, 95.5% caching applied), resets Monday 00:00 UTC. At the limit requests pause; no overage charges. Machine-readable: [api.dl.new/v1/plans](https://api.dl.new/v1/plans).*

| Plan | Price / month | DeepSeek V4.1 Flash / week | or Hy4 Flash / week | or GLM 5.3 Flash / week | Kimi K3.1 / week |
|------|---------------|----------------------------|---------------------|-------------------------|------------------|
| Free | $0 (no card) | 10M | — | — | — |
| Lite | $3 | 25M | — | — | — |
| Starter | $7 | 62M | 100M | 20M | — |
| Plus | $20 | 300M | 450M | 90M | 1.5M |
| Max | $60 | 1B | 1.5B | 300M | 4M |

Ultra Fast plans (DeepSeek V4.1 Flash only, up to 1,200 tok/s): Plus $60 ~120M/week, Max $129 ~260M/week, Pro $500 ~1B/week. 50% off the first month on Starter, Plus and Max.

## Supported Models | 支持模型

- **DeepSeek**: DeepSeek V4.1 Flash (`deepseek/deepseek-v4.1-flash-1214`)
- **Moonshot**: Kimi K3.1 (`moonshotai/kimi-k3.1-pro`)
- **Tencent**: Hy4 Flash (`tencent/hy4-flash`)
- **Z.ai**: GLM 5.3 Flash (`z-ai/glm-5.3-flash`)

## Payment Methods | 支付方式

- 💳 Credit card (Stripe)

## Features | 特色功能

- Fixed monthly bill with a known weekly token allowance, no overage
- Free plan: 10M DeepSeek tokens/week, GitHub sign-in, no card
- One-line install that sets up the coding agent: `curl -fsSL https://dl.new | sh`, then `dl claude` / `dl codex` / `dl opencode`
- Open-source installer and router (Apache 2.0): https://github.com/directionally-local/installer

## Changelog | 更新日志

- `2026-12-23` — Initial entry

---

**Conflict of interest disclosure** | **利益相关声明**: Submitted by Sina Meraji, founder of dl.new (Directionally Local Inc.).
