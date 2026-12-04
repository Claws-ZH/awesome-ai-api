# Qianliu API (千流 API)

Qianliu is a third-party model gateway. Customers select a group when creating an API token. The group determines which models the token can use and how much each call costs. The service was active by September 2026.

## Connecting a client

Use `https://www.plusapi.cn/v1` as the base URL for an OpenAI-compatible chat client. Model discovery at `GET /v1/models` requires a customer token. New accounts start with zero credit. Custom top-ups start at USD 1 of account credit, and checkout displays the amount due. WeChat payment is documented.

[Website](https://www.plusapi.cn/) · [API documentation](https://docs.plusapi.cn/) · [Customer support](https://www.plusapi.cn/customersupport) · [Zotero setup and billing example in Chinese](https://www.plusapi.cn/news/focus/327)

## Pricing examples

The following rates were checked on 29 November 2026. Amounts are in USD-denominated account credit.

| Model and group | Billing unit | Rate |
| --- | --- | --- |
| `deepseek-v4.1-flash` in `Self-Deployed-1` | Per million tokens | 0.1170 for uncached input, 0.0023 for cached input and 0.4680 for output |
| `doubao-seedream-5-5-261028` in `doubao-image-2` | Per image | 0.0221 per output up to 2,601,123 pixels, or 0.0387 in the next tier up to 4,624,220 pixels. Each input image costs an additional 0.00884. |

Check the model and group before estimating a job. [Public pricing](https://www.plusapi.cn/pricing)

## Disclosure

Submitted by xiaodilj-dev, the operator of Qianliu API. The group names above are the labels shown in the customer console.
