# AzYun

> Unified AI API gateway — one OpenAI-compatible API for OpenAI, Claude, Gemini, DeepSeek and other models, pay-as-you-go.

## Quick Facts

| Field | Value |
|---|---|
| Official Website | https://www.azyun.com |
| Pricing Page | https://www.azyun.com/pricing |
| API Docs | https://docs.azyun.com |
| Base Region | Global |
| Site Language | Both (EN/ZH) |
| API Compatible | OpenAI, Anthropic, Gemini |
| Claude Code Support | ✅ |
| Payment Methods | See official website |
| Last Verified | 2026-12-28 |

## Overview

AzYun is a unified AI API gateway. One API key and one base URL (`https://www.azyun.com/v1`) give access to models from OpenAI, Anthropic, Google, DeepSeek and other providers through OpenAI-compatible, Anthropic (`/v1/messages`) and Gemini-format endpoints, so existing OpenAI SDKs and tools can switch by changing the base URL.

The OpenAI-compatible endpoint was verified on 2026-12-28: `GET https://www.azyun.com/v1/models` returns `401 Invalid token` without a token, as expected for a token-authenticated endpoint.

## Supported Models

Model families listed on the official website include:

- OpenAI (GPT series)
- Anthropic (Claude series)
- Google (Gemini series)
- DeepSeek
- xAI (Grok)
- Qwen, GLM, MiniMax, Llama, Mistral and others

See the official pricing/model pages for the current model list.

## Pricing

Pay-as-you-go, priced at 1.5x official model prices; see the official pricing page (https://www.azyun.com/pricing) for current per-model rates. No subscription is required; billing is by actual usage.

## Features

- Unified API protocol (OpenAI / Anthropic / Gemini formats)
- High-concurrency load balancing
- Transparent pay-as-you-go billing
- Team collaboration

## Pros & Cons

**Pros**

- One key and one base URL for many model families
- OpenAI-compatible, drop-in for existing SDKs and tools
- Transparent pay-as-you-go billing, no subscription

**Cons**

- Newer/smaller gateway; top up small amounts first to validate
- Not yet independently benchmarked

## Review Score

Not yet independently benchmarked.

## Benchmark Results

Not yet independently benchmarked.

## User Reviews

No independent user reviews collected yet.

## Conflict of Interest Disclosure

Submitted by the AzYun operator.

## Changelog

- 2026-12-28 — Initial entry.
