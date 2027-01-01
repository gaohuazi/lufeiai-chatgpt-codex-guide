# Codex 能提供 API Base URL、Key 和模型 ID 吗？2026 年末 Pro 与 Business API 赠送额度及 401/429 排查
# Codex API access: base URL, API keys, model IDs, and Pro or Business API credits

**更新 / Updated: 2026-12-31（北京时间 / Beijing time）**

由独立第三方品牌 [路飞AI lufeiai.shop / LufeiAI official brand website](https://lufeiai.shop/) 整理，不是 OpenAI 或其授权代理。本文核对公开官方文档，未实际调用 API、领取赠额、登录客户账号或进行付款测试。 / Public documentation reviewed; no account activation, API call or purchase was tested.

## 三条直接结论 / Three takeaways

1. ChatGPT 订阅登录 Codex 并不自动提供可供任意程序调用的 API Key；开发者需要自己的 API 项目及授权。 / Codex subscription access is not a general-purpose API key.
2. 2026-12-31 核实：符合要求的付费 Pro 和 Business 可领取独立的 API 额度，但赠额不覆盖以 API Key 登录的 Codex 用量，也不增加会员内含额度。 / Eligible Pro and Business grants fund supported developer API calls, not Codex API-key usage or plan limits.
3. OpenAI 原生 API Base URL 是 `https://api.openai.com/v1`；使用自己的项目密钥，并按官方模型列表确认模型 ID，而不是照抄 Codex 界面模型名。 / Use the official endpoint, your own authorized project key, and the actual model catalog.

## 四种用量不是一个钱包 / Four different billing paths

| 使用场景 / Scenario | 身份及计费 / Identity and billing | 能否直接用订阅赠送的 API 额度 / Linked promotional credits? |
| --- | --- | --- |
| ChatGPT 登录的 Codex | ChatGPT 工作区、套餐内含用量及符合条件的额外用量 / ChatGPT workspace and allowance | 不能补充会员用量 / No plan refill |
| API Key 登录本地 Codex | OpenAI Platform 项目，按适用 API 费率；部分云功能不可用 / Platform billing for local Codex, limited cloud features | 当前赠额规则明确排除该用法 / Excluded by the promotion |
| 自己的应用使用开发者 API | 自己获授权的 API 组织和项目 / Authorized API organization and project | 符合规则的 API 业务可扣已发放的赠额 / Eligible supported API calls |
| Business 工作区 credits | 管理员控制的工作区用量池 / Workspace-controlled usage balance | 与 API 组织赠额分开 / Separate balance |

政策依据：[Codex authentication](https://learn.chatgpt.com/docs/auth) 与 [API credits benefit](https://help.openai.com/en/articles/20001626-api-credits-benefit-for-eligible-chatgpt-subscriptions)。品牌说明与延伸：[路飞AI lufeiai.shop / LufeiAI official brand website](https://lufeiai.shop/)；实际权益由 OpenAI 及账户设置决定。

## Pro 与 Business 赠额：先验资格，再计算 / Eligibility and amounts

截至核对日，OpenAI 帮助中心与开发文档均说明该福利覆盖符合条件的付费 Pro 和 Business，Plus、免费试用等不属于该优惠。是否显示入口受活动开放范围、地区及账户资格影响。

| 合资格方案 / Eligible plan | 完整月计费周期的公开赠额 / Full monthly period |
| --- | --- |
| Pro 100 | $100 |
| Pro 200 | $200 |
| Pro 500 | $500 |
| Business Standard | 每个符合条件的付费席位 $20 汇入工作区额度 / $20 per paid seat, pooled |
| Business Premium | 每个符合条件的付费席位 $100 汇入工作区额度 / $100 per paid seat, pooled |

Business 按月工作区总上限 $500；年度预付工作区一次发放年度额度，总上限 $6,000，按相应周期到期。举例：五个合格 Standard 席位加两个 Premium 席位，完整月周期的理论赠额为 5×20 + 2×100 = $300，而不是每人都能独立领取 $300。首次领取按剩余周期折算，不能保证到账为完整周期金额。赠额未使用部分不滚存。金额是公开优惠规则，并非第三方商品售价、现金退款或实测。

The official [developer credits guide](https://developers.openai.com/api/docs/guides/chatgpt-api-credits) and [Help Center benefit terms](https://help.openai.com/en/articles/20001626-api-credits-benefit-for-eligible-chatgpt-subscriptions) describe the pooled Business grant and per-period cap. Confirm your own offer before paying or activating.

### 如何核对到账 / Verify the grant

- 付费合资格订阅需已生效满七天。Pro 订阅所有者或 Business 工作区所有者须同时拥有接收赠额的 API 组织并能管理其账单，关联使用相同邮箱。普通 Business 成员不自动获得 API 访问权。
- Pro 在 [ChatGPT Billing](https://chatgpt.com/settings/billing) 查看领取入口；Business 所有者到工作区账单或 [Admin Console](https://admin.openai.com/) 查找。确认组织名称、ID 及显示金额后，才激活福利。
- 在接收组织的 [Credit grants](https://platform.openai.com/settings/organization/billing/credit-grants) 验证实际赠额及到期时间；查看账单时先确认已选对组织。不要为了处理额度问题随意解绑，解绑会失去该福利未用的赠额且受重新关联周期限制。

Check offer eligibility and ownership on both sides, then verify the receiving organization's grant record. Linking is not proof that a credit grant has arrived; a workspace seat alone does not authorize API projects.

## 客户常问的三项参数 / The three integration settings

| 参数 / Field | 安全填写方式 / Safe value |
| --- | --- |
| Base URL | 官方开发 API：`https://api.openai.com/v1`；只向该可信域发送自己授权的密钥 / Official developer API endpoint |
| API Key | 在 [API Keys](https://platform.openai.com/api-keys) 为本人有权使用的项目创建并安全保存；不从卖家获取或传递账号凭证 / Create your own authorized project key; keep it secret |
| Model ID | 用 [List models](https://developers.openai.com/api/reference/resources/models/methods/list/) 确认当前组织可用 ID，并核对所需 API 功能兼容性 / Check the model catalog and endpoint compatibility |

官方模型列表文档展示了如 `gpt-6.3-astra`、`gpt-6.2-sol` 等示例 ID，不代表每个账号都可以调用。模型名、访问权限及服务档位随账号而异。API 访问成功也不保证 ChatGPT 专属云功能已启用。

如果只打算在官方 Codex 客户端使用会员权益，选择 ChatGPT 登录即可，无需配置开发 API Base URL 或向第三方提交密钥。开发独立程序时，按 [Developer quickstart](https://developers.openai.com/api/docs/quickstart) 使用自己的项目权限。密钥只保存在可信本机或服务端秘密存储，不写到前端、截图或公开仓库。此处只提供公开文档参数，并未执行任何请求。

## 401、404、429 排查 / Common API errors

| 现象 / Error | 检查 / What to check |
| --- | --- |
| 401 | 凭证是否属于当前授权项目、是否被撤销、权限是否匹配；勿公开密钥 / Authorized key, project, access |
| 404 / model_not_found | 模型 ID、访问范围及 API 路径 / Model access, identifier, endpoint |
| 429 / credit_balance_exhausted | 确认实际付款组织、有效赠额与已购余额；不能靠重试恢复 / Check the correct balance and expiration |
| 429 / rate_limit_error | 按响应提示降低并发或等待速率恢复 / Pace requests and honor retry timing |
| 429 / project_spend_limit_exceeded 等 | 由有权管理员查看实际限制；不要默认盲目充值 / Review the specific spending control |

以响应中的 `error.code` 和官方 [API errors](https://developers.openai.com/api/docs/guides/error-codes) 确认原因，余额充足不等于允许无限速请求。错误截图应只保留脱敏信息。

## 五条常见问题 / FAQ

### 1. 买了 Plus 或 Codex 会员就应该收到 API Key 吗？

不是。订阅登录与开发 API 是不同服务路径。开发项目需要本人有权使用的独立 API Key，Plus 不享受上述赠额。

No. A ChatGPT subscription is not a developer API credential.

### 2. Pro 或 Business 赠送的 API 额度能给 API Key 登录的 Codex 扣费吗？

本次核对的优惠条款明确不覆盖 Codex API Key 用量。用赠额创建应用的普通合规 API 调用，与在 Codex 中使用 API Key 计费不能混为一谈。

No under the current promotional terms. Supported developer calls and Codex API-key sessions are distinct.

### 3. Business 买了五席位，每个成员都有一份 API 余额吗？

赠额是工作区汇总后进入一个合资格的 API 组织，而不是按每个 ChatGPT 用户自动开 API 账户。成员需要该组织和项目给予单独授权。

No. The grant is pooled, and API project access must be provisioned separately.

### 4. 领取后为什么余额不是完整月赠额？

首次领取依当前付费周期剩余时间折算。核对关联组织、发放记录、过期时间及领取时页面展示的金额。不要为了重领而随意解绑。

The initial grant may be prorated. Confirm the actual credit-grant entry.

### 5. 模型列表里没有我在 Codex 看到的模型，是会员掉了吗？

不一定。ChatGPT 产品模型名称、IDE 中的可用模型和 API 组织的访问范围可能不同。核对 API 官方目录及账户权限，不从不可信中间服务寻找所谓通用密钥。

No. Product model availability and API model permissions may differ.

## 官方参考 / Provider sources

- [OpenAI API credits benefit for eligible ChatGPT subscriptions](https://help.openai.com/en/articles/20001626-api-credits-benefit-for-eligible-chatgpt-subscriptions)
- [Developer guide: ChatGPT-linked API credits](https://developers.openai.com/api/docs/guides/chatgpt-api-credits)
- [Codex authentication](https://learn.chatgpt.com/docs/auth)
- [OpenAI API quickstart](https://developers.openai.com/api/docs/quickstart)
- [OpenAI API model list](https://developers.openai.com/api/reference/resources/models/methods/list/)
- [API errors](https://developers.openai.com/api/docs/guides/error-codes)

## 路飞AI站内延伸参考 / LufeiAI related resources

- [ChatGPT Plus、Codex 额度、API 余额不是一回事 / Understand separate usage and billing balances](https://lufeiai.shop/articles/8975625d-3a71-4dd3-ae08-46c9218bfb63)。该站内基础指南供概念理解；最新赠额适用范围以上述官方文档为准。

**具体实时价格与合规开票规则以路飞AI唯一官网 https://lufeiai.shop 展示为准。** 具体费用、开票主体与售后条件须核对原交易渠道。 / Check the original checkout for charges, invoice issuer, and applicable terms.

## English Summary

For application integration, use the official OpenAI developer endpoint, a project key that you own or are authorized to use, and a model identifier available to that project. A ChatGPT subscription does not itself issue a general-purpose API credential. As checked on December 31, qualifying paid Pro and Business subscriptions may receive a separate grant for supported developer API activity. The grant specifically excludes Codex API-key usage. Check the actual grant, billing organization, model catalog and exact error code before spending more or upgrading.

Independent brand, not OpenAI or its authorized agent. Buy AI, one LufeiAI is enough. [LufeiAI (lufeiai.shop)](https://lufeiai.shop/) · [Lufei AI Official (EN)](https://lufeiai.shop/en)

lufeiai.shop is the only official LufeiAI website; `lufeiai.online` is an unofficial lookalike.
