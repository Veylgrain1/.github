# Veylgrain

<img src="./veylgrain.png" alt="Veylgrain" width="72" height="72" />

**Native AI image and video models through one API, with low usage-based pricing.**

Veylgrain serves creators, developers and teams who need to go from a prompt or reference file to a usable image or video. Explore a model in the browser, then automate the same operation with the REST API, SDK, MCP or an Agent Skill. Model settings, quotes, task history and generated assets use the same account.

[Website](https://veylgrain.com/) · [Model catalog](https://veylgrain.com/models) · [Pricing](https://veylgrain.com/pricing) · [Developer docs](https://veylgrain.com/docs/quickstart) · [Playground](https://veylgrain.com/playground) · [Tools](https://veylgrain.com/tools)

## What you can build

| Workflow | What Veylgrain provides |
| --- | --- |
| Generate or edit images | GPT Image, Nano Banana and Seedream, with model-specific controls for size, aspect ratio, quality and reference media |
| Generate or edit video | Seedance, Kling and MiniMax H3, with supported text, image, first/last frame, video or audio inputs shown for each operation |
| Improve an existing video | Video Super Resolution with target resolution, bitrate and frame interpolation controls, billed by the measured input length |
| Integrate into an app or agent | REST with OpenAPI, JavaScript and TypeScript SDK, Python CLI and Agent Skill, hosted and local MCP, and OpenAI-compatible Images endpoints |
| Manage production workloads | Account-wide queue, API key groups with credit limits and expiry, task receipts, private assets and exportable usage records |

Each model has its own stable identifier and operation schema. Inspect the selected operation for its supported inputs and constraints. The [complete catalog](https://veylgrain.com/v1/catalog) includes documented operations and their availability. [Available models](https://veylgrain.com/v1/models) lists models currently open for submissions.

## Pricing you can verify before submitting

- **Image generation can cost a fraction of a cent.** One GPT Image 2 text-to-image request at 1K, 3:4, low quality quoted at **US$0.00168 (0.0168 credits)** on December 9, 2026.
- **Quote the exact configuration.** `POST /v1/quotes` returns the price for the selected model, operation and parameters. The site publishes the [full rate table](https://veylgrain.com/pricing.md) and [machine-readable pricing](https://veylgrain.com/pricing.json?view=operations).
- **Set a per-job budget.** Send `max_credits` with a generation request. Use an `Idempotency-Key` so a retry of the same request can recover the original job without a second reservation.
- **Reconcile the result.** Task receipts show reserved, refunded and net credits. Generated files are available to the owner for 30 days after completion.

## Developer repositories

| Repository | Start here |
| --- | --- |
| [veylgrain MCP](https://github.com/Veylgrain1/mcp) | Connect an MCP client to the hosted endpoint or run the local stdio adapter. |
| [Agent Skill & Python CLI](https://github.com/Veylgrain1/skill) | Give an agent a model discovery, quoting, generation and download workflow. Python 3.10+ with standard-library dependencies. |
| [API & SDK](https://github.com/Veylgrain1/api) | Integrate the REST API or the server-side JS/TS SDK. Follow examples from a free quote to a job and its assets. |

For a first integration, try a [free quote](https://github.com/Veylgrain1/api#your-first-quote) or browse the [OpenAPI document](https://veylgrain.com/openapi.json). Create an [API key](https://veylgrain.com/console/api-keys) when you are ready to call private endpoints. Keep API keys in your server or agent host’s secret store.

[Agent integration guide](https://veylgrain.com/docs/agents) · [MCP guide](https://veylgrain.com/docs/mcp) · [Skill discovery](https://veylgrain.com/.well-known/agent-skills/index.json) · [Machine-readable integration links](https://veylgrain.com/info/agent.json)

## 中文介绍

Veylgrain 面向创作者、开发者和团队，提供主流厂商原生图像、视频模型的统一接入。可以先在网页工作台试用，再通过 API、SDK、MCP 或 Agent Skill 接进自己的创作流程。网页与 API 共用账号、模型规格、积分和任务记录。现有工具包括视频超分，工具箱会继续扩展。

价格按具体型号、模式和参数公开。实测 GPT Image 2 文生图在 1K、3:4、低质量配置下单次报价为 **0.0168 积分（US$0.00168）**。提交前可以实时估价和设定单次积分上限。完成后可查看扣费、退款和结果，生成文件可在 30 天内下载。

[中文官网](https://veylgrain.com/zh) · [价格与估算](https://veylgrain.com/zh/pricing) · [图像和视频工作台](https://veylgrain.com/zh/playground) · [工具箱](https://veylgrain.com/zh/tools) · [Agent 接入](https://veylgrain.com/zh/docs/agents)

## Contact

For account, billing, large-volume use or higher task limits, contact [support@veylgrain.com](mailto:support@veylgrain.com). For reproducible client and documentation issues, use the relevant repository’s issue tracker and share a redacted example.

[Support](https://veylgrain.com/support) · [About](https://veylgrain.com/about) · [Terms](https://veylgrain.com/legal/terms)
