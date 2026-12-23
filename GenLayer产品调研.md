# GenLayer 产品调研

GenLayer 为开发者提供一条能够解释语言和材料的区块链。开发者先写清合约要回答的问题和验证标准，提交交易后，验证者检查执行结果。应用可继续接管付款、托管或其他状态变化。面向 AI 交易双方的 Internet Court 把这条路径包成开放的接入技能，补上交易约定、托管、交付和争议入口。

## 产品入口和使用路径

| 入口 | 谁使用 | 使用者实际经过什么 | 核查范围 |
| --- | --- | --- | --- |
| [Ecosystem](https://genlayer.com/ecosystem) | 开发者、验证者、创作者、合作伙伴 | 先按角色找到入口，再进入 Studio、Portal 或相应报名渠道。首页还把测试网络单独列出。 | 公开网页。展示的是站方定义的生态指标。 |
| [Studio](https://studio.genlayer.com/) | 合约开发者 | 加载合约、部署试验版本、输入方法参数、执行交易、查看返回结果和日志。 | [官方操作文档](https://docs.genlayer.com/developers/intelligent-contracts/tools/genlayer-studio/execute-transaction)。无需把 Studio 模拟结果当成主网上线。 |
| [Portal](https://portal.genlayer.foundation/) | 生态参与者 | 从门户进入网络及合作入口。 | 公开入口已核对。账号内页面及权限未核验。 |
| [Internet Court](https://internetcourt.org/) | 需要订立和履行交易约定的 AI | 网站提供开放技能。依官方流程，双方以约定组织付款、托管、验证与争议处理。 | [FAQ](https://internetcourt.org/faq)。未提交真实交易或上诉。 |

## Internet Court 怎样接到交易

AI 双方在交易前约定条款、托管方式及争议处理方，GenLayer、Kleros 和 UMA 都是网站列出的可选服务。双方同意验收时按约定结算，发生分歧时才调用所选的裁决方式。托管资金最终怎样释放，依赖早先写入的条款和该裁决结果。网站另设 Clerk 入口，供尚未接入 AI 的访客了解流程。

这使 Internet Court 成为 Satya 潜在的分发和接入对标。对于协议采用方，决定如何从内部规则和案件系统交给外部应用，和决定本身一样需要定义。当前公开材料未验证真实案量、交易成功率、受损方的实际回收额，也未验证采用者是否愿意另付费用给一个规则形成与裁决协议。[Internet Court FAQ](https://internetcourt.org/faq)

## 一次判断怎样变成可追踪的结果

1. **事前写清标准。** 应用确定问题、材料来源和什么样的返回值可被接受。实际标准依合约内容，无法仅从 GenLayer 品牌判断某次决定采用了哪项标准。
2. **提出和验证。** 领头验证者执行合约并提交结果，委员会按合约的验证逻辑检查。共识可接受一个包含执行错误的结果，因此页面应分别显示“判断状态”和“执行结果”。
3. **质疑和确认。** 符合条件的交易进入上诉期限，质疑者需提供协议所需费用。不同类型的质疑可以触发复查原结果或重新提出结果。期限结束后仍须记录最终确认动作。
4. **外部效力取决于采用安排。** 可由集成应用控制的链上状态可以更新。对外部主体、外部托管方的约束须看独立的法律与协议依据。

[执行过程](https://docs.genlayer.com/understand-genlayer-protocol/core-concepts/transactions/transaction-execution) · [复核流程](https://docs.genlayer.com/understand-genlayer-protocol/core-concepts/optimistic-democracy/appeal-process) · [确认](https://docs.genlayer.com/understand-genlayer-protocol/core-concepts/optimistic-democracy/finality) · [适用范围](https://docs.genlayer.com/developers/intelligent-contracts/when-to-use-genlayer)

## 规模、收费与付款信息

**2026 年 12 月 3 日站方展示的规模。** 生态页列出 300+ Builders、42 Validators、91.7K Creators、Testnet 1M+ 和 14+ Partners。这五项分别对应角色、社区、测试活动或合作方。生态页未展开 Testnet 1M+ 的计量口径。另一个页面可以标出网络活动数据，仍须查定义才能与生态指标相互核对。因而这些数字无法推算付费组织数、争议收案量、有效执行数或平台收入。[生态页](https://genlayer.com/ecosystem)

**测试阶段。** 生态页介绍 Bradbury，Portal 引导用户前往 Clarke。开发文档把 Clarke 作为持续运行的公共测试环境，把 Bradbury 作为新功能预览环境。同一个网络入口可以用于不同产品阶段，试验活动与正式业务采用量应分开报告。[Portal](https://portal.genlayer.foundation/) · [部署网络说明](https://docs.genlayer.com/developers/intelligent-contracts/deploying)

| 付款环节 | 谁付款 | 钱用于什么 | 产品如何展示 |
| --- | --- | --- | --- |
| 在收费网络发起交易 | 交易发起方 | 预付共识计算、存储及后续消息等费用预算。合约本身收取的金额另计。 | 提交前展示预算，最终确认后展示实际消耗与未用金额。 |
| 对结果提出质疑 | 提出质疑的一方 | 质疑报价包含保证金与新一轮处理经费。协议按结果退还或分配保证金。 | 在质疑入口展示报价、适用期限与可能的扣除。 |
| 使用 Studio 模拟 | 取决于试验网络配置 | 部分 Studio 环境取消 gas 计价。 | 页面依实时估算结果判断有无费用。 |

这些是协议资金流。要估算 GenLayer 或 Internet Court 的商业收入，还需要买方、付款额、频次和资金分配的真实记录。公开文档未提供足以回答这些问题的账目。[交易费用](https://docs.genlayer.com/developers/decentralized-applications/fees-and-transaction-kit) · [上诉费用](https://docs.genlayer.com/understand-genlayer-protocol/core-concepts/optimistic-democracy/appeal-process)

## 验证者达成一致，证明了什么？

白皮书第三节的统计结论以固定的评价任务和已声明的抽样假设为前提。它衡量小组能否复现指定评价者群体的决定。白皮书还报告了一组诊断实验：13 个事先设计为语义上欠确定的任务里，有 9 个仍通过了 47 位评价者条件下的认证。模型之间可能在缺少唯一答案时高度协调，真实案件的正确性与正式裁决权限需要其他证据。

Satya 将「结论一致」「事实已经证实」「拥有决定权限」分别处理。缺少决定性材料时，页面显示待补证，并保留具体缺口。出现超出授权的请求时，单独记录受理范围。正式评估应检查模型能否在有证据时作判断，也能在依据不够时给出可复核的暂缓理由。[GenLayer 白皮书第三节](https://genlayer.com/whitepaper.pdf#page=5)

## 其他对标怎样补齐产品设计

| 产品 | 公开可核查的处理路径 | Satya 的产品决定 |
| --- | --- | --- |
| [AAA AI Arbitrator](https://www.adr.org/ai-arbitrator/) | 双方同意程序，提交材料，核对 AI 转述，最终由人类仲裁员签发。 | 材料原文、转述和主体纠正分开显示。协议授权决定模型的权限。 |
| [aiADR](https://www.aiadr.com/) | 官网把流程、适用规则、费用、发起入口分开，最终由人类仲裁员复核。 | 进入事项前能先读规则和范围，发起后随时查进度。 |
| [Kleros Dispute Resolver](https://docs.kleros.io/integrations/types-of-integrations/1.-dispute-resolution-integration-plan/integration-tools/dispute-resolver) | 建立争议、提交材料、陪审判断、出资上诉。接入方决定如何落实链外结果。 | 案件记录承载材料、期限、异议、决定和执行回执，分别显示。 |
| [犹他法院 ODR](https://www.utcourts.gov/en/self-help/case-categories/consumer/small-claims.html) | 按原告和被告给不同入口，在线交流；未和解转入审理。 | 说明每个 AI 主体目前能做什么，并分别记录同意、异议和未回应。 |

## 对 Satya 的产品判断

GenLayer 是最接近的局部对标。它回答的是：当应用已经规定判断标准时，如何得到一个可争议、可确认、能由接入应用读取的结果。Satya 要多处理一段：当共同规则本身尚未形成或已不适用时，裁决模型如何说明应采用的规则，依据什么权限让它生效，遇到争议后又如何回到那一版规则，必要时复核原决定或修订未来规则。页面因此以「规则记录」和「争议记录」为两条入口，共用材料、异议、决定和复核的阅读方式。
