# Veylgrain

<img src="./veylgrain.png" alt="Veylgrain" width="72" height="72" />

**Access native image and video models from leading AI developers. Video generation starts at 40% of the model maker’s official API price for selected configurations.**

Veylgrain brings native models, media processing and the developer tools to automate both into one platform. Start in the browser, compare exact prices, then run the same workflow through one API key. The video catalog includes [Kling 4.5 Preview](https://veylgrain.com/models/kuaishou-kling-4-5-preview), [PixVerse V7](https://veylgrain.com/models/pixverse-v7-0) and [MAGI-2](https://veylgrain.com/models/sand-ai-magi-2).

[Website](https://veylgrain.com/) · [Model catalog](https://veylgrain.com/models) · [Pricing](https://veylgrain.com/pricing) · [Developer docs](https://veylgrain.com/docs/quickstart) · [Playground](https://veylgrain.com/playground) · [Tools](https://veylgrain.com/tools)

## Why Veylgrain

| Workflow | What Veylgrain provides |
| --- | --- |
| Use native image and video models | Choose across model families from providers including ByteDance, OpenAI, Google, Kuaishou and MiniMax. Each model keeps its own operations, settings and media requirements. |
| Lower your generation cost | Compare published rates by model and operation, then get a live quote for your exact settings. Set a credit ceiling before jobs are accepted. |
| Process images and videos | Use the expanding media toolbox for image and video processing workflows. Browse available tools on the web and call published operations through the same API. |
| Integrate with one API key | Use REST with OpenAPI, a JS/TS SDK, hosted or local MCP, an Agent Skill with a Python CLI, or supported OpenAI Images clients. |
| Run and reconcile work | The browser and API share an account queue and task history. Set API key credit limits and expiry dates, reuse reference assets, and export itemized credit usage. |

Each model has its own stable identifier and operation schema. Inspect the selected operation for its supported inputs and constraints. The [complete catalog](https://veylgrain.com/v1/catalog) includes documented operations and their availability. [Available models](https://veylgrain.com/v1/models) lists models currently open for submissions.

## Seedance video pricing

A **5-second Seedance 2.5 video at 720p costs US$0.432 (4.32 credits)** on Veylgrain, about **62.6% below** the BytePlus ModelArk estimate of US$1.156 for the matching configuration.

| Native model | Output | Veylgrain per video | BytePlus estimate | Savings |
| --- | --- | ---: | ---: | ---: |
| Seedance 2.5 | 480p | US$0.19216 | US$0.514 | 62.6% |
| **Seedance 2.5** | **720p** | **US$0.432** | **US$1.156** | **62.6%** |
| Seedance 2.5 | 1080p | US$1.0692 | US$2.843 | 62.4% |
| Seedance 2.5 Flash | 480p | US$0.12624 | US$0.34 | 62.9% |
| Seedance 2.5 Flash | 720p | US$0.28384 | US$0.76 | 62.7% |

Seedance 2.0 at 720p costs **US$0.284 (2.84 credits)** for the same five-second text-to-video request.

The comparison uses 5-second, 16:9 output without an input video. One credit equals US$0.10. Use the live quote for your settings. [Veylgrain pricing](https://veylgrain.com/pricing) · [BytePlus ModelArk estimates](https://ai.byteplus.com/ark/region:ap-southeast-1/docs/model-pricing)

`POST /v1/quotes` prices the exact model, operation and parameters. Set `max_credits` to limit spend on one job and use an `Idempotency-Key` to recover the same task if a submission is interrupted. Task receipts show reserved, refunded and net credits. Owners can download generated files for 30 days after completion. [Pricing by configuration](https://veylgrain.com/pricing.md) · [Pricing API](https://veylgrain.com/pricing.json?view=operations)

## From one reference to a complete set

Use GPT Image 2.6 Flare or Sunburst to combine up to 16 references in one edit. Supply them in the same order in the browser, the API or an agent. For four variations from a single prompt, Midjourney returns the complete set in one task. Check the [operation schema](https://veylgrain.com/v1/models/midjourney/schema?operation=t2i) for version-specific limits.

## Developer repositories

| Repository | Start here |
| --- | --- |
| [veylgrain MCP](https://github.com/Veylgrain1/mcp) | Connect an MCP client to the hosted endpoint or run the local stdio adapter. |
| [Agent Skill & Python CLI](https://github.com/Veylgrain1/skill) | Give an agent a model discovery, quoting, generation and download workflow. Python 3.10+ with standard-library dependencies. |
| [API & SDK](https://github.com/Veylgrain1/api) | Integrate the REST API or the server-side JS/TS SDK. Follow examples from a free quote to a job and its assets. |

For a first integration, try a [free quote](https://github.com/Veylgrain1/api#your-first-quote) or browse the [OpenAPI document](https://veylgrain.com/openapi.json). Create an [API key](https://veylgrain.com/console/api-keys) when you are ready to call private endpoints. Keep API keys in your server or agent host’s secret store.

[Agent integration guide](https://veylgrain.com/docs/agents) · [MCP guide](https://veylgrain.com/docs/mcp) · [Skill discovery](https://veylgrain.com/.well-known/agent-skills/index.json) · [Machine-readable integration links](https://veylgrain.com/info/agent.json)

## 中文介绍

**一个 API 接入主流厂商的官方原生图像和视频模型，部分视频规格低至官方价的 40%（4 折）。** 以 Seedance 2.5 为例，720p、16:9、5 秒文生视频单次 **4.32 积分（US$0.432）**，较 BytePlus 官方估算低 **62.6%**。同规格的 Seedance 2.5 Flash 单次 **2.8384 积分（US$0.28384）**，Seedance 2.0 单次 **2.84 积分（US$0.284）**。

- **保留原生模型规格。** 各型号独立展示支持的模式、素材、分辨率、时长和其他参数，网页试用和 API 调用使用同一份模型规格。
- **图片与视频处理工具箱。** 从网页使用已开放的工具，或通过统一 API 把媒体处理接入现有工作流。工具目录持续扩展。
- **费用可预估、可控制、可对账。** 查看完整费率，按实际参数报价，给每次任务设积分上限，并按任务或密钥查询消费和退款。
- **网页与开发者工具共用账户。** 从工作台到 REST、SDK、MCP 或 Agent Skill，共用积分、任务记录和生成资产。团队可按用途分组管理 API 密钥，并独立设置密钥额度和到期时间。

[中文官网](https://veylgrain.com/zh) · [价格与估算](https://veylgrain.com/zh/pricing) · [图像和视频工作台](https://veylgrain.com/zh/playground) · [工具箱](https://veylgrain.com/zh/tools) · [Agent 接入](https://veylgrain.com/zh/docs/agents)

## Contact

For account, billing, large-volume use or higher task limits, contact [support@veylgrain.com](mailto:support@veylgrain.com). For reproducible client and documentation issues, use the relevant repository’s issue tracker and share a redacted example.

[Support](https://veylgrain.com/support) · [About](https://veylgrain.com/about) · [Terms](https://veylgrain.com/legal/terms)
