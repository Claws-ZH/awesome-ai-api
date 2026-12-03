# 無忧AI (wuyouai.online)

> Sub2API 架构聚合中转:Claude / Codex / Gemini / Grok / DeepSeek / Kimi / 智谱官 Key 分组,公开倍率与实时监控。

**[Official Website](https://www.wuyouai.online)** · **[Pricing](https://www.wuyouai.online/public/transit)** · **[Monitoring](https://www.wuyouai.online/public/transit?view=monitoring)**

---

## Quick Facts | 基本信息

| Field | Value |
|-------|-------|
| **Founded** | 未确认 |
| **Base Region** | China |
| **Target Users** | Developers |
| **Site Language** | ZH |
| **API Compatible With** | OpenAI / Anthropic |
| **Claude Code Support** | ⚠️ 待实测 |
| **Last Verified** | 2026-12-03 |

## Pricing | 定价

站点通过官方价格页公开逐模型倍率与基础价格(充值比例 1 CNY = 1 USD balance,来自站点公开的 ai-transit.v1 快照):

- 官方价格页: <https://www.wuyouai.online/public/transit>

逐模型价格请以官方价格页为准,本条目不复制快照数字以避免过期。

## Supported Models | 支持模型

据站点公开快照与官网信息:

- **Anthropic**: Claude(官 Key 分组)
- **OpenAI**: GPT / Codex(官 Key 分组)
- **Google**: Gemini
- **xAI**: Grok
- **DeepSeek**: DeepSeek
- **Moonshot**: Kimi
- **Zhipu**: 智谱 GLM(官 Key)

## Payment Methods | 支付方式

- 💳 Alipay / WeChat

## Features | 特色功能

- Sub2API 架构,支持 `ai-transit.v1` 标准快照(`/.well-known/ai-transit.json`)
- 公开倍率与实时监控页面(<https://www.wuyouai.online/public/transit?view=monitoring>)
- 公开 snapshot 接口:`GET /api/public/transit/v1/snapshot`
- 多模型官 Key 分组(Claude 6 分组 / Codex 8 分组等,以官网分组页为准)

## Pros & Cons | 优缺点

**Pros | 优势**
- 运营数据透明:公开倍率、实时监控、标准快照接口
- OpenAI 兼容入口 `/v1/models` 存在(未带 key 返回 401,需 API key)

**Cons | 劣势**
- 模型列表需登录后带 key 才能拉取,外部无法直接核验完整模型目录

## Benchmark Data | 基准数据

暂未实测;等待仓库每日探针回填(当前实测:主页 HTTP 200,`/v1/models` HTTP 401 需 key)。

## User Reviews | 用户评价

- (暂无)

## Changelog | 更新日志

- `2026-12-03` — Initial entry

---

**Conflict of interest disclosure** | **利益相关声明**:
