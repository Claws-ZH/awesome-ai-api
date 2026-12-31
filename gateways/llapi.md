# 灵链云 (llapi.org)

> Disclosure: submitted by the operator of this gateway (运营方自荐).

## Overview

| Field | Value |
|-------|-------|
| Website | https://llapi.org |
| API Base URL | https://llapi.org/v1 |
| Models endpoint | https://llapi.org/v1/models |
| Documentation | https://guide.llapi.org/model-pricing |
| Region | China |
| Operating since | Not publicly disclosed |
| Registered entity | Not publicly disclosed |
| Support | Customer-service group QR code and online feedback on the guide homepage (https://guide.llapi.org) |

## Supported Models

- GPT series (75 models / 13 public groups in total, per the public pricing page)
- Claude series
- DeepSeek series

Full public per-model list and pricing: https://guide.llapi.org/model-pricing (no login required). Group multipliers: https://guide.llapi.org/pricing

## Pricing

| Item | Price |
|------|-------|
| Billing model | Subscription and pay-as-you-go; ¥1 = $1 balance |
| Subscription tiers | 0.175–0.24x multiplier |
| Pay-as-you-go | GPT Pro group 0.27x |
| Example | gpt-6.3-astra ¥1.4 input / ¥7 output per 1M tokens |
| Free tier / signup bonus | None publicly offered |
| Payment methods | Not publicly disclosed here; see https://llapi.org |

## Features

- [x] OpenAI-compatible API (`/v1/chat/completions`, `/v1/models`)
- [x] Claude Code support
- [ ] Anthropic-native API (`/v1/messages`) — not claimed; please probe
- [ ] Gemini-native API — not claimed
- [ ] Streaming (SSE) — please probe
- [ ] Function calling / Tool use — please probe
- [ ] Vision / multimodal — please probe
- [ ] Prompt caching — please probe

## Benchmark Results

Pending maintainer probe of `/v1/models` per the daily process. No self-reported latency or uptime figures.

## Review

| Dimension | Score (1-5) |
|-----------|-------------|
| Pricing transparency | Public per-model pricing; score left to maintainers |
| Model coverage | 75 models / 13 public groups |
| Stability | Pending probe |
| Support | Customer-service group + online feedback |
| Documentation | https://guide.llapi.org |

## Notes

No referral or invite links. Upstream details are not publicly disclosed; the operator is happy to provide what maintainers require.
