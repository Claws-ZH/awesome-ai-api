# Modelry

> OpenAI-compatible API endpoint serving DeepSeek models. Prepaid, per-token billing with published peak/off-peak pricing.

**[tokenaimodels.com](https://tokenaimodels.com)** · **[Pricing (machine-readable)](https://tokenaimodels.com/pricing.json)** · **[API](https://api.tokenaimodels.com/v1)**

---

## Quick Facts

| Field | Value |
|-------|-------|
| **Founded** | Not disclosed |
| **Base Region** | China (operator) · serves global developers |
| **Target Users** | Developers |
| **Site Language** | EN + FR/DE/ES/JA locales |
| **API Compatible With** | OpenAI |
| **Claude Code Support** | ❌ |
| **Last Verified** | 2026-12-13 |

## Pricing

*Prices in USD per 1M tokens. Peak hours: Mon-Fri 01:00-04:00 and 06:00-10:00 UTC; all other hours (including weekends) are off-peak. Declared as data fields in pricing.json (peak_hours_utc, peak_days).*

| Model | Input (off-peak) | Output (off-peak) | Input (peak) | Output (peak) |
|-------|------|------|------|------|
| deepseek-chat | $0.25 | $1.45 | $0.50 | $2.90 |
| deepseek-reasoner | $1.10 | $4.75 | $2.20 | $9.50 |

Cached input: deepseek-chat $0.006 off-peak / $0.012 peak; deepseek-reasoner $0.044 / $0.088.

The mapping between these model ids and DeepSeek's current official version names is not published, so no "Official / Diff" comparison is claimed.

## Supported Models

- **DeepSeek**: deepseek-chat, deepseek-chat-lite, deepseek-reasoner

## Payment Methods

- 💳 Credit card

## Features

- OpenAI-compatible (`/v1/chat/completions`, `/v1/models`)
- Machine-readable pricing: peak/off-peak windows as data fields, not prose
- Prepaid credits with per-key spend caps
- Order record per payment; usage statement per call

## Pros & Cons

**Pros**
- Peak/off-peak pricing declared in a JSON file clients can apply mechanically
- Cache-hit pricing published alongside input/output prices
- No card required to start

**Cons**
- DeepSeek models only — no Claude/GPT/Gemini here
- Short public operating history
- Benchmark latency/uptime not published yet

## Review Score

Not self-assigned — the leaderboard score is automated from probes. Operator does not self-rate.

## Benchmark Data

Not measured by us. See the daily probe data in data/gateways.json.

## User Reviews

None yet — this is a new entry.

## Changelog

- `2026-12-13` — Initial entry

---

**Conflict of interest disclosure**: Self-submitted by the Modelry operator (affiliation disclosed, per CONTRIBUTING).
