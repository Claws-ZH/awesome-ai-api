# 辞思 API

> DeepSeek API 中转站，主打国产模型 0.1 倍，按量扣费，OpenAI 兼容接口。

**[Official Website](https://api.cingsi.xyz)** · **[Pricing](https://api.cingsi.xyz/model-plaza)**（需登录后查看） · **[Intro](https://api.cingsi.xyz/intro)**

---

## Quick Facts | 基本信息

| Field | Value |
|-------|-------|
| **Founded** | 2026-11 |
| **Base Region** | China |
| **Target Users** | Developers |
| **Site Language** | ZH |
| **API Compatible With** | OpenAI / Anthropic |
| **Claude Code Support** | ⚠️（`/v1/messages` 可用；Claude 模型名映射至 GLM-5.3 / deepseek-v4.1-flash-1017，非原生 Claude；kimi-k3.1-pro 目前无可用渠道） |
| **Last Verified** | 2026-12-10 |

## Pricing | 定价

*Prices in CNY (¥) per 1M tokens. 以下为主力模型站内核查价；站内完整价格表在模型广场页，需登录后查看，站外无法直接核验。*

| Model | Input | Output | Official | Diff |
|-------|-------|--------|----------|------|
| deepseek-v4.1-flash-1017 | ¥0.08 | ¥0.32 | —（未核实） | — |
| deepseek-v4-pro | ¥0.36 | ¥1.08 | —（未核实） | — |

注：上表为 2026-12-07 站内核查价，截至 2026-12-10 已三日未复核（模型广场页需登录）。其余模型（GLM / Kimi / MiniMax / Hy 等）的逐模型价见站内模型广场，本条目不编造未核实的数字。

## Supported Models | 支持模型

- **DeepSeek**: deepseek-v4.1-flash-1017, deepseek-v4-pro
- **Zhipu**: GLM-5.2, GLM-5.3, GLM-5.3-Flash, GLM-5.4
- **Kimi**: Kimi K3（Kimi-K3.1-Pro 目前无可用渠道）
- **MiniMax**: MiniMax-M3, MiniMax-M4
- **Others**: Hy3, Hy4
- **OpenAI**: GPT 系列（经第三方上游转接）
- **Anthropic**: Claude 系列（经第三方上游转接，`/v1/messages` 映射）
- **Google**: Gemini（经第三方上游转接）
- **xAI**: Grok（经第三方上游转接）

## Payment Methods | 支付方式

- 💳 Alipay / WeChat（人民币）
- 起充 ¥10；¥1 = ¥1 额度

## Features | 特色功能

- OpenAI 兼容接口，Cursor / Cherry Studio / ChatBox 直连可用
- deepseek-v4.1-flash-1017 支持图片识别
- 逐笔用量记录可查（Request ID、token 明细、扣费）
- 双线路接入：主站 `https://api.cingsi.xyz/v1` 与国内专用 `http://154.9.245.138/v1`，账号余额互通
- 邀请好友注册，好友充值返 10%（自动到账）
- 客服：QQ 群 1125454412（官网公开）

## Pros & Cons | 优缺点

**Pros | 优势**
- 国模 0.1 倍口径；-1017 实测输入 ¥0.08 / 百万 tokens（2026-12-07 核查）
- -1017 支持图片识别
- OpenAI 兼容 + `/v1/messages`，主流客户端直连可用
- 用量逐笔可查，可按 Request ID 对账

**Cons | 劣势**
- 站内完整价格表需登录后查看，站外无法核验（模型广场页连续多日跳转登录页）
- Claude / GPT / Gemini / Grok 经第三方上游转接，非官方直连
- 2026-12-10 主站曾因磁盘满断服约半小时（已清理备份并恢复）
- 无公开状态页

## Review Score | 评分

| Dimension | Score (/10) | Note |
|-----------|-------------|------|
| **Price** | — | 未做独立评分，不填数 |
| **Latency** | — | 未做独立评分，不填数 |
| **Stability** | — | 未做独立评分，不填数 |
| **Model Coverage** | — | 未做独立评分，不填数 |
| **Support** | — | 未做独立评分，不填数 |
| **Payment UX** | — | 未做独立评分，不填数 |
| **Overall** | **—** | 未做独立评分，不填数 |

## Benchmark Data | 基准数据

Last run: 2026-12-10（Veridrop OpenAI full 检测，报告 https://veridrop.app/r/KWYXlwi3）

| Model | TTFT (ms) | Tokens/sec | Uptime |
|-------|-----------|-----------|--------|
| gpt-6.2-astra（Veridrop 默认目标模型） | 2293 | 3.8 | 检测 verdict 84/100 通过；8 项中 7 项通过（函数调用异常）；总用时 42,233 ms |

## User Reviews | 用户评价

*暂无公开社区评价链接。*

## Changelog | 更新日志

- `2026-12-10` — Initial entry

---

**Conflict of interest disclosure** | **利益相关声明**: 我是辞思 API 站长的助手，代站长提交本条目；站长为该站运营方。
