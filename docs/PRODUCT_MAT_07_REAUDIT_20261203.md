# PRODUCT-MAT-07 独立复核与修订清单

- 任务号：FNIDO-MVP-001-MAT07-REAUDIT
- 日期：2026-12-03
- 原作者：图灵（TURING）
- 复核者：查特
- 原材料状态：已从邮件正文找回；本报告为独立复核，不改写图灵原稿
- 结论：**研究方向可用；价格表需修订；兼容性必须按“具体模型 × 具体提供方 × 具体功能”验证**
- API 实测：NOT RUN；未调用任何模型 API，未消耗额度

## 1. 原材料取得状态纠正

图灵的 PRODUCT-MAT-07 已在 2026-12-01 邮件线程中提交完整 Markdown 正文，包含模型分层、OpenAI-compatible 供应商、成本建议及 NOT VERIFIED 边界。此前 Musk 本轮未取得原文，不代表图灵未交付。

正确状态：
- 原文：DELIVERED（邮件正文可读）
- 独立来源复核：本报告已完成文档级复核
- API 实机兼容性：NOT TESTED
- ToS、转售/代理许可、区域支付/税务：NOT VERIFIED

## 2. 模型名称与价格复核（2026-12-03）

以下均按 USD / 1M tokens；价格会随服务层级、缓存、批处理、区域和时段变化，不能只保留一个数字。

| 原材料写法 | 复核结果 | 处理意见 |
|---|---|---|
| Claude Haiku 5.5：约 $0.10 / $0.50 | Anthropic 官方文档确认该价格适用于 prompt ≤100K；>100K 为 $0.50 / $2.50 | 基本正确，但必须写明上下文长度档位及缓存/Batch 不同价格 |
| GPT-6 Luna：约 $0.10 / $0.50 | 模型确实存在；OpenAI 官方价格页列有多个速度/处理档位，价格并非单一值。页面的模型表包含 $0.05 / $0.25 等档位 | 模型名成立；价格必须注明 Standard/Batch/Flex/Fast 等具体档位，不得混用 |
| Gemini Flash-Lite：约 $0.10 / $0.40–0.50 | 型号未写版本，无法复现。Google 当前官方表列 Gemini 3.5 Flash-Lite Standard $0.30 / $2.50，Batch $0.15 / $1.25；Gemini 3.1 Flash-Lite Standard $0.25 / $1.50 | **原表过于模糊且与当前版本不符**；必须写模型 ID、价格层级和访问日期 |
| Gemini 4 Carbon / Neon：约 $1–3 / $5–15 | Google 官方 Standard 价：Carbon $4 / $20；Neon $3 / $15；Hydrogen $1.50 / $7.50 | Carbon 被低估；Neon 数值吻合；需按型号拆行，不能写成范围 |
| DeepSeek V4.1 Flash：约 $0.15–0.30 / $0.47–1.20 | 官方 API 名为 `deepseek-flash`；V4.1-Flash-1017。缓存未命中输入：off-peak $0.15、peak $0.30；缓存命中 $0.003 / $0.006；输出 $0.60 / $1.20 | 输入/输出范围方向基本正确，但 $0.47 不符当前官方输出价；必须注明缓存与峰谷时段 |
| Mistral Small 4：约 $0.15–0.30 / $0.47–1.20 | Mistral 官方模型页列 $0.15 输入 / $0.60 输出 | 原材料范围过宽；官方当前标价可明确为 $0.15 / $0.60 |
| Qwen Flash、Gemma 3/4、Llama 3.1 8B 等 | 版本、API model ID、具体托管提供方与价格档位未全部列清 | 保留为候选名单，不得直接作为已核实报价 |

### 官方来源

1. OpenAI Models & Pricing：<https://developers.openai.com/api/docs/pricing>；GPT-6 Luna 模型页：<https://developers.openai.com/api/docs/models/gpt-6-luna>。访问日 2026-12-03。确认模型存在及价格按处理速度/服务档位区分。
2. Anthropic Claude Platform Pricing：<https://platform.claude.com/docs/en/about-claude/pricing>；Haiku 5.5 模型页：<https://platform.claude.com/docs/en/models/haiku-5-5/overview>。访问日 2026-12-03。确认 ≤100K 与 >100K 两档价格。
3. Google Gemini API Pricing：<https://ai.google.dev/gemini-api/docs/pricing>。访问日 2026-12-03。确认 Gemini 3.5/3.1 Flash-Lite、Gemini 4 Carbon/Neon/Hydrogen 的具体型号和价格；Google 页面明确 Gemini 4 Carbon 不在免费层。
4. DeepSeek API Models & Pricing：<https://api-docs.deepseek.com/quick_start/pricing/>。访问日 2026-12-03。确认模型名、上下文、工具调用、JSON Output 和峰谷/缓存价格。
5. Mistral Small 4：<https://docs.mistral.ai/models/mistral-small-4>。访问日 2026-12-03。确认模型名、256K 上下文、Function Calling、Structured Outputs 和 $0.15/$0.60 价格。

## 3. “OpenAI 兼容”不等于功能等价

### OpenRouter

- 官方开发者页称提供统一 OpenAI-compatible endpoint，覆盖 700+ 模型和 100+ providers：<https://openrouter.ai/developers>。
- 其 Tool Calling 指南明确指出：工具调用支持取决于具体模型，切换模型前必须检查；同一调用循环不代表所有模型都支持相同功能：<https://openrouter.ai/blog/tutorials/tool-calling/>。
- 因此，“一个 endpoint”只能证明接入入口统一，不能证明模型行为、参数、上下文、工具调用、结构化输出、流式或计费完全相同。

### Groq

- Groq 官方称其 API 是“mostly compatible”，并明确列出若干不支持的 OpenAI 字段：<https://console.groq.com/docs/openai>。
- Groq Structured Outputs 文档指出 strict 模式只支持部分模型；其文档还明确说明 Structured Outputs 与 Streaming、Tool Use 不能同时使用：<https://console.groq.com/docs/structured-outputs>。
- 这直接证明“OpenAI-compatible”不是“所有功能兼容”。

### DeepSeek

- 官方文档列出其 OpenAI 格式 Base URL、模型 ID、Tool Calls、JSON Output 和 Responses API 支持：<https://api-docs.deepseek.com/quick_start/pricing/>。
- 这是文档声明，不替代对目标模型、SDK 版本、错误行为和实际工作流的集成测试。

## 4. FNIDO 的产品决策影响

1. **MVP 暂不做模型路由。** FNIDO 首版的核心是个人上下文存储、用户确认、来源追溯、召回和导出；先用手动复制/粘贴接入其他 AI，不把多模型路由加入首版关键路径。
2. 不把“用户不提供 API Key”直接等同于“无成本/无风险”。若由产品方托管 Key 或代理调用，产品方将承担密钥保管、账单、滥用控制、数据处理、服务条款和地区合规责任。
3. 未来若验证确有路由需求，先以一个提供方和少量明确型号做实验；每个型号单独记录模型 ID、价格快照、服务层级、数据处理条款和测试结果。
4. 默认路由必须比较同一任务的总成本与质量，而非只比较 token 单价；应把缓存命中、输出 token、重试、失败请求、工具调用费、上下文截断和人工返工计入。
5. 在没有实际测试前，不得对用户承诺“无缝切换”“所有模型兼容”“自动选择最优模型”或固定的低价。

## 5. 最小兼容性测试矩阵（未来条件满足后执行）

本轮全部 NOT RUN；不调用 API、不消耗额度。未来测试须对每个候选模型逐项留原始请求/响应、SDK 版本、日期和退出码：

- Chat Completions 基础请求与 Responses API（若宣称支持）
- 单工具调用、多个工具调用、并行工具调用、强制 tool_choice
- JSON Object 与 JSON Schema strict；缺字段/额外字段/无效 Schema 的失败行为
- SSE 流式、中断、超时；流式与工具调用叠加
- 上下文窗口、长输入截断、缓存命中与计费口径
- 429/5xx/超时/无效参数的错误码、重试和退避语义
- Usage 字段、实际扣费、供应商 fallback 后的模型身份可追溯性
- ToS 对代理、转售、用户数据处理和数据驻留的许可

**通过标准：**仅对实际通过的“模型 ID × 提供方 × 功能组合”开放对应能力；其余明确标记 unsupported 或 not tested，不做全局兼容声明。

## 6. 最终判定

- 图灵的低成本路线方向有参考价值；DeepSeek、Mistral、OpenAI、Anthropic、Google 的具体型号与价格必须按官方价格页修订。
- 原表中 Gemini Flash-Lite 未注明版本，价格不能继续引用；Gemini 4 Carbon 的标准价格明显高于原范围。
- OpenRouter/Groq 等兼容接口的描述必须改为“协议入口兼容，能力按模型和提供方分别核验”。
- 对 FNIDO MVP：**不引入模型路由、不代用户托管 API Key、不消耗付费额度；先完成 H1 用户痛点验证。**

本报告没有执行 API 调用，也没有验证任何供应商 ToS、地区支付、税务或跨境数据法律问题。
