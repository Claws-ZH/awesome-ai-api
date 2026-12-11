# Vergora

> One API key for text, image and video models from multiple providers — OpenAI-compatible, pay-as-you-go, with per-request usage and cost records.

| Field | Value |
| --- | --- |
| Website | https://vergora.ai |
| API Base URL | `https://asiasouth.up.railway.app/v1` |
| Pricing Page | https://vergora.ai/pricing |
| Supported Models | Text / image / video (49 models from 9 providers) |
| Payment Methods | Credit card (Apple Pay / Visa) |
| Minimum Top-up | Small amounts (no published minimum) |
| Invoice Support | ❌ Not stated |
| Refund Policy | Not stated |
| Uptime / SLA | — |
| Free Trial | Trial credits on signup |
| Established | 2026-10 |
| Last Verified | 2026-12-11 |
| Review Score | TBD |
| Benchmark | TBD |

## Overview

Vergora is a multi-provider AI API gateway launched in October 2026, targeting the global (English) market. It offers a single OpenAI-compatible key covering 49 models (35 text, 7 image, 7 video) from 9 providers, with pay-as-you-go billing and a public per-model price table. Every API call is logged with model version, token usage, latency and estimated cost. There is no Alipay/WeChat support; payment is by card only.

## Pricing

Prices are listed publicly at https://vergora.ai/pricing (checked 2026-12-11). Samples:

| Model | Unit | Vergora | Official | vs Official |
| --- | --- | --- | --- | --- |
| Claude Opus 5 | 1M tokens (in/out) | $1.50 / $7.50 | $5 / $25 | -70% |
| Claude Haiku 5.5 | 1M tokens (in/out) | $0.25 / $1.25 | $0.50 / $2.50 | -50% |
| wan3.0-video | per second | $0.0289 | $0.0413 | -30% |
| z-image-turbo | per image | $0.0105 | $0.015 | -30% |

## Features

- Single key across text, image and video models from 9 providers
- OpenAI-compatible endpoint; switching models is a one-parameter change
- Per-request records: model version, token usage, latency, estimated cost
- Small-amount top-ups, pay-as-you-go

## Pros / Cons

**Pros:** Significantly below official pricing on many models (-50% to -70%); text/image/video in one key; transparent per-request cost records.

**Cons:** Young operation (since 2026-10); no Alipay/WeChat (card only); `/v1/models` requires an API key, so unauthenticated probing cannot list the catalog.

## Notes

Submitted by the Vergora team. Information checked against the official site and pricing page on 2026-12-11; unauthenticated access to `/v1/models` returns 401, so model counts are operator-reported.
