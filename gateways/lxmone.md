# 万有引力 API (WanYou API · lxmone.xyz)

> 统一多模态 AI 视频 / 图片 / 音频 / 大模型 API 网关｜提供 OpenAI 兼容异步接口与 MIT 开源 MCP Server、ComfyUI 及 n8n 插件。Unified multimodal AI API gateway covering 102 live video, image, audio, and LLM models with transparent pay-as-you-go pricing and open-source developer integrations.

**[Official Website (ZH)](https://lxmone.xyz/zh/)** · **[API Endpoint](https://lxmone.xyz/v1)** · **[Pricing & Live Catalog](https://lxmone.xyz/zh/models)** · **[Docs](https://lxmone.xyz/docs/)** · **[MCP Server](https://github.com/wyun100/lxmone-mcp-server)**

---

## Quick Facts | 基本信息

| Field | Value |
|-------|-------|
| **Founded** | 2026 |
| **Base Region** | China / Global |
| **Target Users** | Developers / AI Video & ComfyUI Studios / Automation Builders (Cursor, Codex, n8n) |
| **Site Language** | Both (ZH / EN) |
| **API Compatible With** | Both (OpenAI-compatible `/v1/videos`, `/v1/images/generations`, `/v1/chat/completions` & Anthropic `/v1/messages`) |
| **Claude Code / MCP Support** | ✅ (Remote Streamable HTTP `https://lxmone.xyz/mcp` & local `npx -y lxmone-mcp-server` stdio) |
| **Last Verified** | 2026-12-30 |

## Pricing | 定价

*Pay-as-you-go with no monthly fee and automatic refund/credit release on failed generations. Live per-model pricing across all 102 online models (53 video, 24 image, 2 audio, 23 LLM) is publicly verifiable at [lxmone.xyz/zh/models](https://lxmone.xyz/zh/models). Production pipelines are recommended to default to stable per-second video routes:*

| Category | Model ID (Stable Per-Second / Per-Image) | Public Price (CNY) | Notes |
|----------|------------------------------------------|--------------------|-------|
| Video | `seedance-2.6-flash` | ¥0.18/s (480p) · ¥0.22/s (720p) · ¥0.45/s (1080p) | Fast motion draft & production (ref video ¥0.25/s–¥0.55/s) |
| Video | `seedance-2.6` | ¥0.25/s (720p) · ¥0.45/s (1080p) · ¥0.55/s (4K) | Up to 30 ref images + 10 ref videos + 10 ref audios |
| Video | `seedance-2.6-g` | ¥0.45/s (720p) · ¥1.35/s (1080p) · ¥2.10/s (4K) | High-SLA official relay route |
| Video | `wan3.0-video` | From ¥0.15/s | Alibaba Wan 3.0 video generation |
| Video | `kling-4.5-preview` | From ¥0.25/s | Kling 4.5 video generation |
| Video | `happywan` | From ¥0.18/s | Long-shot & multi-reference video |
| Video | `minimax-h3` | From ¥0.06/s | Native audio-video generation |
| Video | `pixverse-v7` | From ¥0.25/s | Stylized & motion video |
| Image | `gpt-image-2.6` | ¥0.01–¥0.02 / image | High-throughput image generation & editing |
| Image | `seedream-5.5` | ¥0.12 / image (1K) | Multi-reference poster & portrait editing |
| Image | `nano-banana-3` | ¥0.15–¥0.20 / image | Native high-res & RGBA transparent output |

**Billing & Policy Notes:**
- Minimum top-up: ¥10 via Alipay (CNY) / \$2 via USDT/USDC (USD); pay-as-you-go with no subscription fee.
- Failed or timed-out async video/audio generations automatically release frozen credits (¥0 billed).
- Live catalog API is publicly queryable without authentication via the MCP catalog tools or [lxmone.xyz/zh/models](https://lxmone.xyz/zh/models).

## Supported Models | 支持模型

- **Video (53 models)**: Seedance 2.6 / 2.6 Flash / 2.5, Alibaba Wan 3.0, Kling 4.5 Preview, MiniMax H3 (native audio-video), HappyWan, PixVerse V7, Grok Imagine Video 1.5
- **Image (24 models)**: GPT Image 2.6, Seedream 5.5, Nano Banana 3, Midjourney v8.2, Grok Imagine Image 2.0
- **Audio & Music**: TTS, Suno v5.5, MiniMax Music 3
- **LLMs (23 models)**: OpenAI-compatible and Anthropic-compatible chat/reasoning models (full live list on `/zh/models`)

## Payment Methods | 支付方式

- 💳 Alipay (支付宝，¥10 起充)
- 🪙 Crypto (USDT / USDC，\$2 起充)

## Features | 特色功能

- **Original multimodal orchestration layer (not a thin `new-api` reskin)**: Normalizes incompatible upstream async video/audio/image protocols into a single OpenAI-compatible `/v1/videos` & `/v1/images/generations` schema with automatic failure refunding.
- **Official MCP Registry server (`io.github.wyun100/lxmone-mcp-server`)**: MIT-licensed [`lxmone-mcp-server`](https://github.com/wyun100/lxmone-mcp-server) (`v0.3.1`) exposing 9 tools (catalog, live pricing, workflow recommender, image/video/audio/music generation, and safe `get_video_task` resume without double-billing) for Cursor, Codex CLI, Claude Code, and Antigravity.
- **Official Comfy Registry nodes (`comfyui-wanyou-api`)**: MIT-licensed [`ComfyUI-WanYou-API`](https://github.com/wyun100/ComfyUI-WanYou-API) (`v0.2.2`, 7 nodes) with zero-local-VRAM cloud video generation, `last_frame` `IMAGE` tensor shot-to-shot chaining, and isolated local key file (`ComfyUI/user/lxmone_api_key.txt`).
- **n8n Community Node (`n8n-nodes-lxmone`)**: MIT-licensed [`n8n-nodes-lxmone`](https://github.com/wyun100/n8n-nodes-lxmone) (`v0.1.4`) for automated batch video/image workflows.

## Pros & Cons | 优缺点

**Pros | 优势**
- One API key spans 102 video, image, audio, and LLM models with low entry threshold (¥10 Alipay / \$2 crypto) and automatic failure refunds
- Maintained MIT open-source integrations across Cursor/Codex (MCP), n8n, and ComfyUI
- Transparent public Chinese/English per-model pricing pages and comparison guides

**Cons | 劣势**
- Does not provide corporate VAT special invoices (专票) or enterprise procurement contracts
- Not suitable for strict Mainland China data-residency compliance or single-vendor high-volume workloads that rely on official vendor-exclusive features (use Volcengine Ark / Alibaba Bailian / Kling official direct APIs instead)

## Review Score | 评分

*Pending independent community evaluation.*

## Benchmark Data | 基准数据

*Pending automated daily `awesome-ai-api` probe runs against `https://lxmone.xyz`.*

## User Reviews | 用户评价

- [Official MCP Registry listing (`io.github.wyun100/lxmone-mcp-server`)](https://registry.modelcontextprotocol.io/v0.1/servers?search=wyun100)
- [ComfyUI Official Registry (`comfyui-wanyou-api`)](https://registry.comfy.org/nodes/comfyui-wanyou-api)
- [npm package (`lxmone-mcp-server`)](https://www.npmjs.com/package/lxmone-mcp-server)

## Changelog | 更新日志

- `2026-12-30` — Initial entry submitted by operator with live pricing, open-source MCP/ComfyUI/n8n links, and explicit affiliation disclosure

---

**Conflict of interest disclosure** | **利益相关声明**: Submitted by the WanYou API (`lxmone.xyz`) operator (`wyun100`). All pricing, API documentation, and MIT open-source integration repositories linked above are publicly verifiable.
