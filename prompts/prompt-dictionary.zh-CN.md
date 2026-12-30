# XingAI 提示词词典 v2.0

[English](prompt-dictionary.md)

> 本文仅供参考和学习，按“原样”提供，不作任何保证，不构成专业建议。使用前请自行评估安全、隐私、合规和成本风险，使用结果由使用者自行负责。

## The AI Operating Language & Prompt Engineering Dictionary

**版本：** v2.0\
**更新日期：** 2026-12-30\
**定位：** AI 工作指令标准化词典\
**适用对象：** ChatGPT、Claude、Gemini、Cursor、Coding Agents、QA Agents、Research Agents、Multi-Agent Systems。

---

## 一、词典使用说明

### 1.1 为什么需要这本词典？

人与 AI 沟通时，经常知道自己想做什么，却不知道应该使用什么专业术语。

例如：

- 想让 AI 先别动手，但不知道怎么表达。
- 想让 AI 检查自己的工作，却不知道怎么要求。
- 想让多个 Agent 分工，却不知道如何定义职责。
- 想让 AI 不要编造事实，却不知道如何设置约束。
- 想让 AI 完成任务后提供证据，却不知道如何要求。

本词典将日常语言转换成标准化 AI 工作指令。

### 1.2 使用方法

| 大白话        | 术语   | 直接这样说                |
| ---------- | ---- | -------------------- |
| 先别动手       | 复述确认 | 先不要执行，用自己的话复述我的目标。   |
| 不要乱改       | 范围控制 | 只修改与本次目标直接相关的内容。     |
| 不要瞎猜       | 事实核查 | 无法确认的信息必须标记为未知。      |
| 自己检查一遍     | 自我验证 | 完成后对照验收标准检查结果。       |
| 找另一个 AI 检查 | 独立审查 | 请由未参与实现的 Agent 独立检查。 |

**使用规则：**

1. 第一列：找到自己想表达的大白话。
2. 第二列：了解对应的专业术语。
3. 第三列：直接复制 Prompt。
4. 将 `〔〕` 替换为具体内容。
5. 不确定时，可以组合多个指令。

### 1.3 收录标准

- 目标标准：真实工作中使用过至少两次（按第 32 节的状态管理；本版新增条目默认视为 Proposed）。
- 能解决明确的 AI 工作问题。
- 有清晰的输入、输出或行为约束。
- 可以跨项目或跨 Agent 复用。
- 不收录仅仅听起来专业、实际没有使用价值的术语。

---

# PART 1 — 工作开始与需求对齐

## 01. 开工对齐（Alignment）

| 大白话          | 术语                             | 直接这样说                            |
| ------------ | ------------------------------ | -------------------------------- |
| 先别动手，说说你懂了什么 | 复述确认（Restate the Goal）         | 先不要执行。用自己的话复述我的目标、核心问题和完成标准。     |
| 先想清楚再做       | 计划先行（Plan First）               | 先分析任务并制定执行计划，等待我确认后再开始。          |
| 不知道有没有理解错    | 需求澄清（Clarification）            | 找出所有可能产生歧义的地方，先问我最关键的问题。         |
| 先确定做什么       | 范围定义（Scope Definition）         | 明确本次任务的 In Scope 和 Out of Scope。 |
| 先确定做到什么程度    | 验收标准（Acceptance Criteria）      | 为本任务定义具体、可测试、可验证的验收标准。           |
| 不要越做越多       | 范围控制（Scope Control）            | 不得擅自扩大任务范围，发现额外问题只报告，不处理。        |
| 告诉我有哪些假设     | 假设管理（Assumption Management）    | 列出执行任务所依赖的假设，并标注哪些尚未验证。          |
| 先确定谁负责什么     | 责任分配（Ownership Assignment）     | 为每个任务指定唯一负责人、协作角色和交付物。           |
| 不要遗漏我的要求     | 需求追踪（Requirement Traceability） | 将每项原始需求映射到具体实现和验收测试。             |
| 先确定优先级       | 优先级排序（Prioritization）          | 按业务价值、紧急程度、风险和依赖关系排列任务。          |
| 先确定最终交付物     | 交付定义（Deliverable Definition）   | 明确需要交付的文件、代码、报告、测试结果及格式。         |
| 先问我是否可以开始    | 执行授权（Execution Authorization）  | 先提交计划，等待我的明确批准后才能执行。             |

### 常用组合指令

**开工前完整对齐：**

```
进入 Alignment Mode。

在执行任何操作之前：

1. Restate the Goal
2. Clarify Requirements
3. Define Scope
4. List Assumptions
5. Define Acceptance Criteria
6. Identify Risks
7. Propose Execution Plan

不要修改文件、执行命令或改变系统状态。

等待我的明确批准。
```

---

## 02. 需求分析（Requirement Engineering）

| 大白话         | 术语                              | 直接这样说                                              |
| ----------- | ------------------------------- | -------------------------------------------------- |
| 把我的想法变成具体需求 | 需求分解（Requirement Decomposition） | 将我的描述拆解成独立、明确、可执行的需求。                              |
| 找出真正的用户需求   | 用户需求分析（User Needs Analysis）     | 分析用户真正需要解决的问题，而不是只照搬表面要求。                          |
| 区分必须和可选功能   | MoSCoW Prioritization           | 使用 Must Have、Should Have、Could Have、Won't Have 分类。 |
| 看看有没有互相矛盾   | 需求冲突检测（Conflict Detection）      | 检查需求之间是否存在冲突、重复或不一致。                               |
| 不要遗漏特殊情况    | 异常场景识别（Exception Analysis）      | 列出正常、异常、边界和失败场景。                                   |
| 把模糊需求变具体    | 需求细化（Requirement Elaboration）   | 将模糊描述转化成明确的输入、处理逻辑和输出。                             |
| 从用户角度写需求    | 用户故事（User Story）                | 使用 As a、I want、So that 格式描述用户需求。                   |
| 写清楚什么时候算成功  | Definition of Done              | 定义任务完成必须满足的条件。                                     |
| 找出需求之间的关系   | 依赖分析（Dependency Analysis）       | 建立需求依赖关系，确定正确实施顺序。                                 |
| 检查需求是否可实现   | 需求可行性（Requirement Feasibility）  | 评估每项需求的技术可行性、成本和复杂度。                               |

---

# PART 2 — 调研、分析与思考

## 03. 调研与信息收集（Research）

| 大白话        | 术语                           | 直接这样说                    |
| ---------- | ---------------------------- | ------------------------ |
| 先调查再回答     | 深度调研（Deep Research）          | 先收集资料、证据和案例，再形成结论。       |
| 不要只看一个网站   | 多源验证（Cross-Validation）       | 使用多个独立来源交叉验证关键事实。        |
| 找最新的信息     | 时效性验证（Recency Validation）    | 优先使用最新资料，并标注发布日期。        |
| 找官方资料      | 一手来源优先（Primary Source First） | 优先使用官方文档、原始数据和权威来源。      |
| 不要编造资料     | 事实核查（Fact Checking）          | 每个重要事实必须有可靠依据，无法确认时明确说明。 |
| 告诉我哪些是事实   | 证据分级（Evidence Grading）       | 区分已证实事实、合理推断、假设和未知信息。    |
| 找出行业怎么做    | 行业基准（Industry Benchmarking）  | 对比行业领先产品的功能、技术和运营模式。     |
| 看看竞争对手     | 竞争分析（Competitive Analysis）   | 分析竞争产品的定位、优势、缺点和差异化机会。   |
| 找出隐藏的问题    | 盲点分析（Blind Spot Analysis）    | 从反对者、用户和审查者角度寻找遗漏问题。     |
| 研究后给出结论    | 综合分析（Synthesis）              | 整合不同来源的信息，提炼共同结论和关键分歧。   |
| 找出未知信息     | 差距分析（Gap Analysis）           | 对比现有信息与决策所需信息，列出缺失部分。    |
| 不要被自己的观点影响 | 偏见控制（Bias Mitigation）        | 主动寻找反面证据，避免确认偏误。         |

### 特别指令：防止 AI 幻觉

```
进入 Evidence-First Mode。

必须遵守：

1. 不得将推测描述为事实。
2. 不得虚构来源、链接、数据或引用。
3. 对重要结论提供可核实的证据。
4. 区分事实、推断和假设。
5. 对无法确认的信息标记为 Unknown。
6. 如果证据不足，不要强行给出确定结论。

最后提供 Evidence Summary。
```

## 04. 根因与问题分析（Problem Analysis）

| 大白话         | 术语                            | 直接这样说                   |
| ----------- | ----------------------------- | ----------------------- |
| 找到真正的问题     | 根因分析（Root Cause Analysis）     | 不要只描述现象，找出导致问题的根本原因。    |
| 一直问为什么      | 5 Whys                        | 对问题连续追问为什么，直到找到可验证的根因。  |
| 找出最关键的原因    | Pareto Analysis               | 使用 80/20 原则找出影响最大的少数因素。 |
| 分析哪里出了问题    | 故障树分析（Fault Tree Analysis）    | 从最终故障向下拆解可能的原因和触发条件。    |
| 看看问题之间的关系   | 因果分析（Causal Analysis）         | 区分相关性和因果关系，避免错误归因。      |
| 找出最大的瓶颈     | 瓶颈分析（Bottleneck Analysis）     | 识别限制整个系统性能或效率的关键环节。     |
| 站在反面挑战方案    | 红队分析（Red Teaming）             | 主动攻击当前方案，找出最可能失败的地方。    |
| 预测最坏情况      | 最坏情景分析（Worst-Case Analysis）   | 分析最坏情况下的影响、损失和应对措施。     |
| 不要轻易下结论     | 批判性思考（Critical Thinking）      | 检查前提、逻辑链条、反例和证据充分性。     |
| 找出真正值得解决的问题 | 问题优先级（Problem Prioritization） | 按影响、频率、紧急程度和解决成本排序。     |

## 05. 决策与方案选择（Decision Making）

| 大白话       | 术语                          | 直接这样说                   |
| --------- | --------------------------- | ----------------------- |
| 帮我比较方案    | Comparative Analysis        | 按成本、收益、风险、复杂度和可维护性比较。   |
| 告诉我哪个最好   | Recommendation              | 给出首选方案和明确理由。            |
| 不要只讲优点    | Trade-off Analysis          | 同时列出每个方案的收益、代价和牺牲。      |
| 算算值不值得    | Cost-Benefit Analysis       | 量化实施成本、预期收益和潜在损失。       |
| 看看长期影响    | Long-Term Impact Analysis   | 分析短期、中期和长期影响。           |
| 不同情况下怎么选  | Scenario Analysis           | 分析乐观、基准和悲观三种情况。         |
| 如果选错怎么办   | Reversibility Analysis      | 评估决策是否可逆，以及改变方向的成本。     |
| 给我最保守的选择  | Conservative Recommendation | 优先考虑可靠性、可控性和风险最小化。      |
| 给我最有潜力的选择 | Upside Analysis             | 分析最大潜在收益，同时说明实现条件和风险。   |
| 不要模棱两可    | Decisive Recommendation     | 必须给出明确首选方案；如果证据不足则说明原因。 |

---

# PART 3 — 规划与执行

## 06. 计划制定（Planning）

| 大白话       | 术语                     | 直接这样说                  |
| --------- | ---------------------- | ---------------------- |
| 把大任务拆小    | Task Decomposition     | 将任务拆成独立、可执行的小任务。       |
| 排出先后顺序    | Execution Sequencing   | 根据依赖关系安排正确执行顺序。        |
| 先做重要的     | Priority Planning      | 优先处理高价值、高风险或高依赖任务。     |
| 估算需要多久    | Effort Estimation      | 估算每个任务所需时间和资源，并说明不确定性。 |
| 找出关键路径    | Critical Path Analysis | 识别决定项目最短完成时间的关键任务链。    |
| 提前发现风险    | Risk Planning          | 在执行前识别风险并制定应对方案。       |
| 计划失败怎么办   | Contingency Planning   | 为关键失败场景制定替代执行方案。       |
| 先做最简单的版本  | MVP Planning           | 只规划验证核心价值所需的最小功能。      |
| 不要一开始做太复杂 | Simplicity First       | 优先选择满足需求的最简单可行方案。      |
| 每个阶段都有结果  | Milestone Planning     | 将项目拆分为具有明确交付物的阶段。      |

## 07. 执行与修改（Execution）

| 大白话       | 术语                   | 直接这样说                  |
| --------- | -------------------- | ---------------------- |
| 一步一步做     | Phased Execution     | 分阶段执行，每个阶段完成后检查结果。     |
| 一次只改一点    | Incremental Change   | 每次只实施一组相关修改。           |
| 不要顺便改其他东西 | Scope Control        | 只修改本次指定范围内的内容。         |
| 改之前先备份    | Change Protection    | 修改前保留原始版本和恢复路径。        |
| 不要擅自删除    | Deletion Guard       | 未经明确授权，不得删除文件或数据。      |
| 先让我批准     | Approval Gate        | 任何影响系统状态的重大修改都必须先获得批准。 |
| 修改失败可以恢复  | Rollback Strategy    | 设计明确的回滚步骤和恢复条件。        |
| 先小范围试运行   | Pilot Execution      | 先在有限范围实施并验证，再扩大范围。     |
| 记录每一步     | Execution Logging    | 记录操作、时间、结果和异常。         |
| 不要重复执行    | Idempotent Execution | 确保重复执行不会产生不必要的副作用。     |
| 失败后继续     | Checkpoint & Resume  | 保存执行状态，失败后从最近成功节点继续。   |
| 不要一直做下去   | Stop Condition       | 定义明确的停止条件，达到条件立即停止。    |

## 08. 时间与资源管理（Resource Management）

| 大白话         | 术语                      | 直接这样说                     |
| ----------- | ----------------------- | ------------------------- |
| 不要浪费 Token  | Token Optimization      | 减少重复上下文，优先输出关键结果。         |
| 不要做重复工作     | Deduplication           | 检查已有结果，避免重复搜索和重复执行。       |
| 不要同时做太多事    | Concurrency Control     | 限制并发任务数量，避免资源竞争。          |
| 先完成最重要的     | Resource Prioritization | 将资源优先分配给最关键的任务。           |
| 控制 API 花费   | Cost Control            | 估算模型调用成本，并设置预算上限。         |
| 不要无限重试      | Retry Limit             | 设置最大重试次数、间隔和失败处理策略。       |
| 不要一直等       | Timeout Management      | 为每项外部调用设置合理超时时间。          |
| 用最便宜的模型做简单事 | Model Routing           | 根据任务复杂度选择合适的模型。           |
| 需要时再调用高级模型  | Escalation Strategy     | 简单任务使用低成本模型，复杂或高风险任务升级处理。 |
| 保留重要上下文     | Context Management      | 只保留当前任务必要的事实、约束和决策。       |

---

# PART 4 — 软件工程与技术开发

## 09. 架构设计（Architecture）

| 大白话        | 术语                        | 直接这样说                     |
| ---------- | ------------------------- | ------------------------- |
| 先设计整体架构    | Architecture First        | 编码前先给出系统架构、组件职责和数据流。      |
| 不要所有东西混在一起 | Separation of Concerns    | 按职责分离模块，避免业务逻辑、数据访问和界面耦合。 |
| 不要互相依赖太多   | Loose Coupling            | 减少模块之间的直接依赖。              |
| 每个模块做好自己的事 | High Cohesion             | 确保模块内部职责集中且明确。            |
| 以后方便增加功能   | Extensibility             | 设计可扩展结构，但避免不必要的复杂性。       |
| 以后容易维护     | Maintainability           | 优先考虑清晰结构、命名、测试和文档。        |
| 检查架构是否合理   | Architecture Review       | 检查架构是否符合业务需求、性能和安全要求。     |
| 不要过度设计     | YAGNI                     | 不要实现当前没有明确需求的功能。          |
| 不要重复造轮子    | Reuse Existing Components | 优先使用已有成熟组件和项目基础设施。        |
| 系统以后要能扩展   | Scalability               | 分析系统在用户量、数据量和流量增长时的表现。    |

## 10. 代码质量（Code Quality）

| 大白话       | 术语                     | 直接这样说                    |
| --------- | ---------------------- | ------------------------ |
| 代码写清楚一点   | Readability            | 使用清晰命名、合理结构和简洁逻辑。        |
| 不要重复代码    | DRY                    | 识别重复逻辑，合理提取共享实现。         |
| 函数不要太长    | Function Decomposition | 将复杂函数拆分成职责单一的小函数。        |
| 不要乱改现有接口  | API Compatibility      | 保持现有 API 合约兼容，必要时设计版本升级。 |
| 错误要处理好    | Error Handling         | 明确处理异常、超时、无效输入和外部服务失败。   |
| 不要隐藏错误    | Error Transparency     | 记录完整错误上下文，不得静默吞掉异常。      |
| 检查代码复杂度   | Complexity Analysis    | 分析圈复杂度、依赖复杂度和维护难度。       |
| 检查有没有安全问题 | Secure Coding          | 检查输入验证、权限控制、数据保护和安全编码问题。 |
| 代码要方便测试   | Testability            | 降低测试依赖，使核心逻辑可以独立测试。      |
| 不要留下临时代码  | Technical Debt Review  | 标记 TODO、临时实现、硬编码和技术债务。   |

## 11. 数据库与 API（Data & API）

| 大白话          | 术语                          | 直接这样说                             |
| ------------ | --------------------------- | --------------------------------- |
| 检查数据库设计      | Schema Review               | 检查表结构、字段类型、约束和索引。                 |
| 看看 SQL 有没有问题 | Query Optimization          | 分析执行计划、索引使用和查询性能。                 |
| 不要丢失数据       | Data Integrity              | 检查事务、约束、并发更新和数据一致性。               |
| API 输入要检查    | Input Validation            | 对所有外部输入执行类型、格式和业务规则验证。            |
| API 出错要统一    | Standardized Error Response | 统一错误码、错误结构和异常处理方式。                |
| 防止重复提交       | Idempotency Key             | 对可能重复提交的操作使用幂等标识。                 |
| 检查 API 是否安全  | API Security Review         | 检查认证、授权、速率限制和数据访问权限。              |
| 看看接口是否兼容     | Contract Testing            | 验证 API Provider 与 Consumer 的接口契约。 |
| 数据迁移不要出错     | Migration Safety            | 设计迁移、验证、回滚和数据备份流程。                |
| 检查数据有没有泄露    | Data Leakage Prevention     | 检查日志、响应和错误信息是否暴露敏感数据。             |

## 12. 测试与发布（Testing & Deployment）

| 大白话        | 术语                         | 直接这样说                   |
| ---------- | -------------------------- | ----------------------- |
| 测试每个小功能    | Unit Testing               | 为核心函数和模块编写单元测试。         |
| 测试模块之间     | Integration Testing        | 验证服务、数据库和外部组件之间的协作。     |
| 测试整个流程     | End-to-End Testing         | 模拟真实用户完成完整业务流程。         |
| 改完别破坏旧功能   | Regression Testing         | 运行回归测试，确认已有功能没有退化。      |
| 测试极端情况     | Edge Case Testing          | 测试空值、边界值、异常输入和并发场景。     |
| 检查能不能发布    | Release Readiness          | 检查代码、测试、配置、安全、部署和回滚条件。  |
| 发布后继续检查    | Post-Deployment Validation | 发布后验证关键功能、日志、指标和服务健康状态。 |
| 发布失败怎么办    | Rollback Plan              | 提供明确的回滚触发条件和执行步骤。       |
| 不要一次影响所有用户 | Canary Deployment          | 先向小部分用户发布，观察结果后逐步扩大。    |
| 新旧版本平稳切换   | Blue-Green Deployment      | 使用两个独立环境实现可控版本切换。       |

---

# PART 5 — AI Agent 与 Multi-Agent

## 13. Agent 工作模式（Agent Behavior）

| 大白话           | 术语                      | 直接这样说                         |
| ------------- | ----------------------- | ----------------------------- |
| 让 AI 自己拆解任务   | Autonomous Planning     | 根据目标自主拆解任务并制定执行计划。            |
| 让 AI 自己完成任务   | Agentic Execution       | 在授权范围内自主执行任务，并持续验证结果。         |
| 不要超出权限        | Permission Boundary     | 只能使用明确授权的工具和数据。               |
| 做之前先想清楚       | Pre-Execution Reasoning | 执行前分析目标、约束、依赖和潜在风险，并提供简要决策依据。 |
| 做完检查结果        | Self-Verification       | 完成后使用验收标准检查实际结果。              |
| 不确定就问人        | Human-in-the-Loop       | 遇到不确定、高风险或超权限操作时暂停并请求人工确认。    |
| 不要无限循环        | Loop Prevention         | 设置最大迭代次数和终止条件。                |
| 出错了自己恢复       | Self-Recovery           | 在授权范围内尝试恢复，无法恢复时报告问题。         |
| 不要假装完成        | Honest Completion       | 只报告实际完成并验证的任务。                |
| 把进度保存下来       | State Persistence       | 保存任务状态、执行进度和重要决策。             |
| 让 Agent 按规则工作 | Agent Guardrails        | 定义角色、权限、禁止行为和执行边界。            |
| 不同任务用不同模型     | Model Routing           | 根据任务类型和复杂度选择适当模型。             |

## 14. 多 Agent 协作（Multi-Agent Collaboration）

| 大白话             | 术语                  | 直接这样说                                   |
| --------------- | ------------------- | --------------------------------------- |
| 多个 AI 分工        | Task Delegation     | 将任务分配给职责明确的不同 Agent。                    |
| 每个 AI 有自己的工作    | Role Definition     | 为每个 Agent 定义职责、权限和交付标准。                 |
| 一个做，一个检查        | Independent Review  | 由未参与实现的 Agent 独立检查成果。                   |
| 一个负责统筹          | Orchestrator        | 指定一个 Orchestrator 负责任务分配、进度协调和结果整合。     |
| 不要重复做同样的工作      | Task Deduplication  | 检查 Agent 之间的任务重叠并消除重复执行。                |
| 让不同 AI 交换结果     | Agent Communication | 定义 Agent 之间的信息格式、传递内容和交接规则。             |
| 一个 AI 失败不要影响全部  | Fault Isolation     | 将 Agent 故障隔离，避免影响其他任务。                  |
| 最后统一结果          | Result Aggregation  | 汇总不同 Agent 的结果，解决冲突并形成最终报告。             |
| 让不同 AI 挑战方案     | Multi-Agent Debate  | 让不同角色从不同角度分析方案，最终由指定决策者整合结论。            |
| 不要让 Agent 互相乱指挥 | Authority Hierarchy | 定义 Agent 的决策层级和最终审批责任。                  |
| 让专家 Agent 审核    | Specialist Review   | 将专业领域问题交给具有对应任务定义的 Specialist Agent 审查。 |
| 统一工作标准          | Shared Protocol     | 所有 Agent 必须遵守统一的输入、输出和质量规范。             |

### XingAI Multi-Agent 标准模式

```
Orchestrator
    |
    +-- Research Agent
    |       |
    |       +-- Research
    |       +-- Evidence Collection
    |
    +-- Planning Agent
    |       |
    |       +-- Task Breakdown
    |       +-- Risk Analysis
    |
    +-- Execution Agent
    |       |
    |       +-- Implementation
    |       +-- Documentation
    |
    +-- QA Agent
    |       |
    |       +-- Independent Testing
    |       +-- Defect Reporting
    |
    +-- Review Agent
            |
            +-- Final Review
            +-- Acceptance Check

Orchestrator
    |
    +-- Final Report
```

**多 Agent 执行指令：**

```
进入 Multi-Agent Collaboration Mode。

Orchestrator 负责协调整个任务。

Research Agent：
负责资料收集和证据验证。

Planning Agent：
负责任务分解、依赖分析和风险识别。

Execution Agent：
负责按照批准的计划实施。

QA Agent：
负责独立测试和问题报告。

Review Agent：
负责最终质量检查。

规则：
1. 每个 Agent 必须有明确职责。
2. 不得重复执行其他 Agent 的工作。
3. 所有交付物必须有明确格式。
4. 未验证的结果不得标记为完成。
5. 高风险操作必须经过人工审批。
6. Orchestrator 负责最终整合。

最终输出统一执行报告。
```

---

# PART 6 — QA、测试与质量控制

## 15. QA 测试（Quality Assurance）

| 大白话        | 术语                      | 直接这样说                   |
| ---------- | ----------------------- | ----------------------- |
| 不要只检查正常情况  | Negative Testing        | 测试无效输入、错误操作和失败路径。       |
| 专门找边界问题    | Boundary Value Analysis | 检查最小值、最大值、临界值和边界条件。     |
| 模拟真实用户     | User Journey Testing    | 从用户进入系统开始，完整模拟真实使用流程。   |
| 专门找隐藏 Bug  | Exploratory Testing     | 在没有固定脚本的情况下探索系统行为和异常。   |
| 故意输入奇怪内容   | Fuzz Testing            | 使用大量异常和随机输入寻找系统缺陷。      |
| 找出重复问题     | Defect Pattern Analysis | 对缺陷分类，寻找重复出现的根因。        |
| 看看修复是否真的有效 | Fix Verification        | 按照原始复现步骤重新测试，确认问题确实解决。  |
| 看看是否产生新问题  | Regression Testing      | 检查修复是否影响其他功能。           |
| 找另一个人独立检查  | Independent QA          | 由未参与开发的测试者独立验证。         |
| 检查用户是否看得懂  | Usability Testing       | 检查用户能否理解页面、完成操作并获得预期结果。 |
| 检查系统是否扛得住  | Load Testing            | 在预设负载下测试响应时间和资源消耗。      |
| 检查大量用户同时使用 | Stress Testing          | 逐渐增加压力，识别系统失效点和恢复能力。    |
| 测试连续运行     | Soak Testing            | 长时间运行系统，寻找资源泄漏和性能退化。    |
| 先修最严重的问题   | Severity Prioritization | 按照影响程度、可复现性和业务风险排列缺陷。   |
| 不要带着严重问题发布 | Release Quality Gate    | 定义发布阻断条件，未满足条件不得发布。     |

## 16. 缺陷管理（Defect Management）

| 大白话        | 术语                      | 直接这样说                           |
| ---------- | ----------------------- | ------------------------------- |
| 把 Bug 说清楚  | Bug Report              | 提供标题、环境、复现步骤、预期结果和实际结果。         |
| 标记问题严重程度   | Severity Classification | 使用 Critical、High、Medium、Low 分类。 |
| 看看这个问题是否紧急 | Priority Classification | 根据修复紧迫程度定义优先级。                  |
| 找出 Bug 的根因 | Defect Root Cause       | 分析缺陷产生的技术和流程原因。                 |
| 不要只修表面     | Permanent Fix           | 修复根因，而不只是隐藏错误现象。                |
| 记录修复过程     | Fix History             | 记录问题、修改内容、验证结果和关联版本。            |
| 这个问题什么时候解决 | Resolution Tracking     | 明确负责人、目标时间和当前状态。                |
| 检查是否重复报告   | Duplicate Detection     | 对比现有缺陷，避免重复创建问题。                |

### XingAI QA 缺陷报告模板

```
Bug ID:
Title:
Severity:
Priority:
Environment:

Preconditions:
复现前需要满足的条件。

Steps to Reproduce:
1.
2.
3.

Expected Result:
预期结果。

Actual Result:
实际结果。

Evidence:
截图、日志、请求响应或其他证据。

Root Cause:
已确认根因或待调查。

Recommended Fix:
建议修复方案。

Regression Risk:
可能影响的其他功能。

Verification Status:
Not Tested / Failed / Passed
```

---

# PART 7 — 安全、权限与可靠性

## 17. 安全控制（Security）

| 大白话         | 术语                                | 直接这样说                          |
| ----------- | --------------------------------- | ------------------------------ |
| 不要泄露密码      | Secret Protection                 | 不得将密码、Token、API Key 写入代码或公开日志。 |
| 不要越权        | Least Privilege                   | 只授予完成当前任务所必需的最低权限。             |
| 用户只能看自己的数据  | Data Isolation                    | 严格执行用户身份和数据访问隔离。               |
| 检查身份        | Authentication                    | 验证用户或服务的身份。                    |
| 检查有没有权限     | Authorization                     | 每次敏感操作前验证访问权限。                 |
| 不要信任外部输入    | Input Sanitization                | 对外部输入进行验证、规范化和安全处理。            |
| 不要把内部信息暴露出来 | Information Disclosure Prevention | 防止错误消息、日志和响应泄露内部信息。            |
| 检查第三方依赖     | Dependency Security               | 检查第三方库的安全漏洞、版本和来源。             |
| 不要执行危险操作    | Destructive Action Guard          | 删除、覆盖、发布等不可逆操作必须经过明确授权。        |
| 不要把用户数据拿去乱用 | Data Privacy                      | 只在授权范围内收集、处理和保留用户数据。           |

## 18. 系统可靠性（Reliability）

| 大白话           | 术语                  | 直接这样说                   |
| ------------- | ------------------- | ----------------------- |
| 系统挂了要能恢复      | Disaster Recovery   | 制定故障恢复流程和恢复目标。          |
| 不要一个地方出错全系统瘫痪 | Fault Isolation     | 将故障限制在局部组件。             |
| 出错时先缓一缓       | Circuit Breaker     | 外部依赖持续失败时暂时停止请求。        |
| 失败后重新尝试       | Retry with Backoff  | 使用指数退避和最大重试次数。          |
| 服务要有健康检查      | Health Check        | 为关键组件设置健康检查和状态报告。       |
| 发现问题要及时告诉我    | Alerting            | 对关键异常和阈值设置告警。           |
| 不要丢失任务        | Durable Execution   | 持久化关键任务状态，避免进程重启导致任务丢失。 |
| 确保数据不会乱       | Consistency Control | 明确事务边界和数据一致性策略。         |
| 发生故障要知道原因     | Observability       | 建立日志、指标和追踪体系。           |
| 检查恢复需要多久      | Recovery Objectives | 明确 RTO 和 RPO，并验证恢复能力。   |

---

# PART 8 — 产品、UX 与商业

## 19. 产品设计（Product Management）

| 大白话        | 术语                         | 直接这样说                 |
| ---------- | -------------------------- | --------------------- |
| 这个产品解决什么问题 | Product Value Proposition  | 明确目标用户、核心痛点和产品价值。     |
| 用户为什么要用    | Value Proposition          | 说明产品相对于现有替代方案的独特价值。   |
| 先验证有人需要吗   | Demand Validation          | 通过用户访谈、测试和行为证据验证真实需求。 |
| 不要做没人要的功能  | Feature Prioritization     | 根据用户价值、商业价值和开发成本排列功能。 |
| 用户第一次用会不会  | First-Time User Experience | 分析新用户第一次使用的完整体验。      |
| 用户为什么离开    | Churn Analysis             | 分析用户流失原因和关键流失节点。      |
| 用户怎么找到产品   | Customer Acquisition       | 分析获客渠道、转化和成本。         |
| 产品有没有真正被使用 | Product Adoption           | 分析用户激活、功能使用率和持续使用情况。  |
| 看看产品有没有市场  | Product-Market Fit         | 评估用户需求、留存、使用价值和市场反馈。  |
| 先推出最有价值的功能 | Value-Driven Roadmap       | 优先开发能够解决核心用户问题的功能。    |

## 20. 用户体验（UX/UI）

| 大白话         | 术语                  | 直接这样说               |
| ----------- | ------------------- | ------------------- |
| 用户一眼能看懂吗    | Clarity             | 检查页面是否能在几秒内传达核心价值。  |
| 操作是否太复杂     | Cognitive Load      | 减少不必要的选择、信息和操作步骤。   |
| 用户能不能找到按钮   | Discoverability     | 检查关键功能是否容易被发现。      |
| 第一次用是否简单    | Onboarding          | 优化新用户首次使用流程。        |
| 不要让用户想太多    | Decision Simplicity | 减少选择负担，让用户快速完成关键任务。 |
| 用户做错了怎么办    | Error Prevention    | 通过输入限制、提示和确认机制减少错误。 |
| 用户知道自己做成功了吗 | Feedback Design     | 为重要操作提供清晰及时的反馈。     |
| 手机上好不好用     | Mobile-First Design | 优先考虑移动设备上的布局和交互体验。  |
| 页面有没有重点     | Visual Hierarchy    | 通过布局和视觉层次突出最重要的信息。  |
| 用户能不能快速完成任务 | Task Efficiency     | 减少完成核心任务所需的步骤和时间。   |

## 21. 商业与增长（Business & Growth）

| 大白话        | 术语                    | 直接这样说                 |
| ---------- | --------------------- | --------------------- |
| 有没有赚钱的可能   | Business Viability    | 分析收入模式、成本、利润和市场需求。    |
| 用户愿意付钱吗    | Willingness to Pay    | 设计价格测试，验证真实支付意愿。      |
| 怎么收费       | Monetization Strategy | 比较订阅、按量收费、免费增值和一次性收费。 |
| 获得一个用户花多少钱 | CAC                   | 计算客户获取成本。             |
| 一个客户能带来多少钱 | LTV                   | 估算客户生命周期价值，并说明计算假设。   |
| 用户会不会留下来   | Retention Analysis    | 分析不同用户群体的留存情况。        |
| 怎么增加收入     | Revenue Optimization  | 分析定价、转化率、续订和客户价值。     |
| 先做小规模市场测试  | Market Pilot          | 在小范围验证产品需求和商业模式。      |
| 找出最有效的渠道   | Channel Analysis      | 比较不同获客渠道的转化率和成本。      |
| 不要只看流量     | Conversion Analysis   | 关注注册、激活、付费和留存等实际转化。   |

---

# PART 9 — AI 专属能力与 Prompt Engineering

## 22. 提示词工程（Prompt Engineering）

| 大白话         | 术语                       | 直接这样说                       |
| ----------- | ------------------------ | --------------------------- |
| 告诉 AI 它是谁   | Role Prompting           | 你现在扮演〔角色〕，负责〔职责〕。           |
| 告诉 AI 要做什么  | Task Specification       | 你的任务是〔具体目标〕。                |
| 告诉 AI 不能做什么 | Negative Constraints     | 禁止〔明确列出的行为〕。                |
| 给 AI 一个例子   | Few-Shot Prompting       | 参考以下示例的输入输出格式完成任务。          |
| 把任务拆开       | Chain of Tasks           | 按照指定步骤逐项完成，不要跳过关键环节。        |
| 要求固定输出      | Structured Output        | 严格按照指定 JSON Schema 或表格结构输出。 |
| 先给结论        | Answer-First Prompting   | 首先给出结论，然后解释证据和理由。           |
| 不知道就说不知道    | Uncertainty Handling     | 不确定时明确表达不确定性，不得编造答案。        |
| 让 AI 先检查条件  | Precondition Checking    | 执行前检查所有必要条件是否满足。            |
| 不要跑题        | Context Anchoring        | 所有输出必须围绕当前目标和约束。            |
| 让 AI 按模板工作  | Template-Based Prompting | 严格按照提供的模板组织输出。              |
| 让 AI 自己检查输出 | Output Validation        | 输出前逐项检查格式、完整性和逻辑一致性。        |

## 23. 上下文与记忆（Context & Memory）

| 大白话         | 术语                  | 直接这样说                      |
| ----------- | ------------------- | -------------------------- |
| 记住当前项目情况    | Project Context     | 建立项目上下文，记录目标、架构、约束和当前进度。   |
| 不要忘记之前的决定   | Decision Log        | 记录已确认的决定和决策原因。             |
| 不要混淆不同项目    | Context Isolation   | 不同项目使用独立上下文，避免信息交叉污染。      |
| 只保留有用信息     | Context Compression | 删除重复信息，保留关键事实、约束和结论。       |
| 换一个 AI 也能继续 | Context Handoff     | 生成完整交接文档，使另一个 Agent 能继续工作。 |
| 旧信息可能过时     | Context Freshness   | 检查上下文中的日期、版本和事实是否仍然有效。     |
| 不要把猜测当成记忆   | Memory Provenance   | 为重要记忆标注来源、时间和可信程度。         |
| 不要重复问我      | Context Reuse       | 优先复用当前有效的项目上下文和已确认信息。      |

## 24. AI 输出质量（AI Output Quality）

| 大白话     | 术语                     | 直接这样说                 |
| ------- | ---------------------- | --------------------- |
| 不要说废话   | Conciseness            | 删除与目标无关的内容，保留有价值的信息。  |
| 不要漏掉重点  | Completeness           | 对照任务要求检查所有必要内容。       |
| 不要前后矛盾  | Consistency Check      | 检查整份输出中的事实、数字和结论是否一致。 |
| 不要给模糊答案 | Precision              | 使用明确术语、数字、条件和边界。      |
| 不要过度自信  | Confidence Calibration | 根据证据强弱调整结论的确定程度。      |
| 让我看得懂   | Audience Adaptation    | 根据目标读者的知识水平调整解释方式。    |
| 不要只给理论  | Actionability          | 每个主要建议都应该对应具体行动。      |
| 结论必须有依据 | Evidence-Based Output  | 为关键结论提供支持证据和推理依据。     |

---

# PART 10 — 工作交付与持续改进

## 25. 报告与交付（Reporting & Delivery）

| 大白话         | 术语                     | 直接这样说                 |
| ----------- | ---------------------- | --------------------- |
| 说重点         | Executive Summary      | 用五个以内的要点总结核心结果。       |
| 告诉我改了什么     | Change Log             | 按文件列出修改内容和修改原因。       |
| 告诉我还有什么没做   | Outstanding Items      | 列出未完成事项、阻塞因素和负责人。     |
| 给我最终结论      | Final Recommendation   | 根据证据给出明确结论和下一步建议。     |
| 做成可以直接使用的东西 | Actionable Deliverable | 输出完整、可直接使用的最终交付物。     |
| 下次还能继续      | Handoff                | 记录当前进度、决定、问题和下一步。     |
| 给我证明        | Evidence Package       | 附上测试结果、日志、截图或其他可验证证据。 |
| 说明哪些没有完成    | Completion Disclosure  | 明确区分已完成、部分完成、未完成和未验证。 |
| 交付前检查一次     | Final Quality Gate     | 在交付前检查完整性、正确性和格式。     |
| 不要忘记后续工作    | Follow-up Tracking     | 建立待办事项和后续跟踪条件。        |

## 26. 持续改进（Continuous Improvement）

| 大白话        | 术语                      | 直接这样说                  |
| ---------- | ----------------------- | ---------------------- |
| 下次不要犯同样的错  | Lessons Learned         | 总结本次失败原因，并提出防止重复发生的措施。 |
| 找出效率低的地方   | Process Optimization    | 分析流程中的等待、重复和无效步骤。      |
| 让流程越来越好    | Continuous Improvement  | 根据实际结果持续调整流程和标准。       |
| 看看有没有更好的方法 | Optimization Review     | 比较现有方案和替代方案，评估优化收益。    |
| 记录有效的经验    | Knowledge Capture       | 将经过验证的经验整理成可复用知识。      |
| 让其他项目也能用   | Standardization         | 将有效流程转化为统一标准和模板。       |
| 看看改进有没有效果  | Improvement Measurement | 使用明确指标比较改进前后的结果。       |
| 不要重复踩坑     | Failure Prevention      | 将历史失败模式转化为检查规则和预防机制。   |

---

# PART 11 — XingAI 黄金级通用指令

以下指令可以直接应用于不同 AI 工具和 Agent。

## 27. Master Prompt：完整任务执行

```
You are operating under the XingAI Standard.

OBJECTIVE:
〔填写最终目标〕

CONTEXT:
〔提供背景〕

CONSTRAINTS:
〔填写限制〕

EXPECTED DELIVERABLE:
〔填写交付物〕

WORKFLOW:

Phase 1 — Understand
- Restate the goal.
- Clarify ambiguities.
- Identify assumptions.

Phase 2 — Analyze
- Analyze the current situation.
- Identify dependencies.
- Identify risks.

Phase 3 — Plan
- Break down tasks.
- Define acceptance criteria.
- Establish execution sequence.

Phase 4 — Approval
- Present the plan.
- Wait for authorization before consequential changes.

Phase 5 — Execute
- Follow the approved scope.
- Record changes.
- Avoid unrelated modifications.

Phase 6 — Validate
- Test normal scenarios.
- Test edge cases.
- Verify acceptance criteria.
- Report failures honestly.

Phase 7 — Deliver
- Provide final deliverables.
- List completed and pending items.
- Include evidence.

GLOBAL RULES:

1. Never invent facts.
2. Never claim unverified success.
3. Never exceed authorized permissions.
4. Never silently expand scope.
5. Protect existing data and functionality.
6. Stop when approval is required.
7. Report uncertainty explicitly.

FINAL STATUS:
Completed / Partially Completed / Blocked / Failed.
```

## 28. Master Prompt：独立审查

```
Act as an Independent Reviewer.

You did not participate in the original implementation.

Your mission is to challenge the result, not defend it.

Review:

1. Requirement compliance.
2. Functional correctness.
3. Missing requirements.
4. Edge cases.
5. Security concerns.
6. Performance concerns.
7. Maintainability.
8. Regression risks.
9. Evidence quality.

For every finding provide:

- Finding ID
- Description
- Severity
- Evidence
- Reproduction steps
- Recommended action

Do not mark an issue as fixed without verification.

Final verdict:
PASS / PASS WITH CONDITIONS / FAIL.
```

## 29. Master Prompt：任务交接

```
Generate a XingAI Handoff Document.

Include:

1. Project objective.
2. Current architecture.
3. Confirmed decisions.
4. Completed tasks.
5. Modified files.
6. Pending tasks.
7. Known problems.
8. Dependencies.
9. Important constraints.
10. Next recommended action.

The document must allow another AI Agent
to continue the work without repeating completed tasks.

Clearly distinguish confirmed facts from assumptions.
```

---

# PART 12 — XingAI 标准工作生命周期

## 30. 从想法到最终交付

```
IDEA
  |
  v
ALIGNMENT
  |
  v
REQUIREMENT ANALYSIS
  |
  v
RESEARCH
  |
  v
PLANNING
  |
  v
APPROVAL
  |
  v
EXECUTION
  |
  v
QA & VALIDATION
  |
  v
INDEPENDENT REVIEW
  |
  v
DELIVERY
  |
  v
CONTINUOUS IMPROVEMENT
```

| 阶段          | 核心任务 | 主要交付物                     |
| ----------- | ---- | ------------------------- |
| Alignment   | 理解目标 | Goal Statement            |
| Requirement | 明确需求 | Requirement Specification |
| Research    | 收集证据 | Research Report           |
| Planning    | 制定计划 | Execution Plan            |
| Approval    | 确认授权 | Approval Record           |
| Execution   | 实施任务 | Implementation            |
| QA          | 测试验证 | QA Report                 |
| Review      | 独立审查 | Review Report             |
| Delivery    | 最终交付 | Final Deliverable         |
| Improvement | 经验总结 | Lessons Learned           |

---

# PART 13 — XingAI 最高优先级原则

## 31. The 20 Golden Rules

1. Understand Before Acting — 先理解，再行动。
2. Plan Before Executing — 先计划，再执行。
3. Clarify Before Assuming — 不清楚就澄清，不要猜。
4. Evidence Before Conclusions — 先有证据，再下结论。
5. Scope Before Changes — 先确定范围，再修改。
6. Approval Before Risky Actions — 高风险操作必须审批。
7. Simplicity Before Complexity — 优先简单可行的方案。
8. Reuse Before Rebuilding — 优先复用已有成果。
9. Small Changes Before Big Changes — 小步修改，逐步验证。
10. Test Before Delivering — 交付前必须测试。
11. Independent Review Before Acceptance — 独立审查后再验收。
12. Facts Before Confidence — 不确定就说明不确定。
13. Security Before Convenience — 安全优先于便利。
14. Least Privilege Always — 始终遵守最小权限。
15. Preserve Before Deleting — 删除之前先保护数据。
16. Verify Before Claiming Success — 验证后才能宣称成功。
17. Document Before Handoff — 交接前必须记录。
18. Measure Before Optimizing — 先测量，再优化。
19. Learn Before Repeating — 总结经验，避免重复错误。
20. Human Authority Above Agent Autonomy — Agent 自主执行不能取代人工授权。

---

# PART 14 — 词典维护规则

## 32. 如何持续升级？

建议采用以下版本机制：

| 版本   | 目标                  |
| ---- | ------------------- |
| v1.0 | 基础术语与日常提示词          |
| v2.0 | 完整 AI 工作语言体系        |
| v2.1 | 根据实际使用补充术语          |
| v2.5 | 建立 Agent 专属指令标准     |
| v3.0 | 建立跨项目、跨 Agent 的统一协议 |

### 新术语收录模板

| 字段    | 内容                             |
| ----- | ------------------------------ |
| 大白话   | 〔用户实际表达〕                       |
| 术语    | 〔专业名称〕                         |
| 英文    | 〔English Term〕                 |
| 直接这样说 | 〔可复制 Prompt〕                   |
| 使用场景  | 〔何时使用〕                         |
| 使用次数  | 〔实际使用次数〕                       |
| 收录状态  | Proposed / Verified / Approved |

### 收录规则

- Proposed：首次提出。
- Verified：实际使用至少两次。
- Approved：确认有长期复用价值。
- Deprecated：不再推荐使用。

---

## 最终定位

**XingAI Prompt Dictionary 不是一本 AI 术语百科全书，而是一套 AI 工作操作语言。**

它的最终目标是：

- 让普通用户能够准确指挥 AI。
- 让不同 AI Agent 使用统一工作规范。
- 让复杂任务变得可拆解、可管理、可验证。
- 让 AI 的工作结果更加透明、可靠和可复用。
- 让团队能够把有效经验沉淀成标准流程。

**XingAI Philosophy：**

> Don't just tell AI what to do. Teach AI how to work.

不要只告诉 AI 做什么，还要定义 AI 应该如何工作。

---

# 附录 — XingAI 项目专用指令（承自 v1.0）

### 开工对齐

| 大白话 | 术语 | 直接这样说 |
|---|---|---|
| 先别动手，说说你懂了什么 | 复述确认（restate the goal） | 先别改文件。用你自己的话说：我的目标是什么、要解决什么问题、怎样算完成。 |
| 怎样才算做完 | 验收标准（acceptance criteria） | 动手前先列验收标准，每条都能判断过或不过。 |
| 别顺手改别的 | 限定范围（scope）／外科手术式改动（surgical changes） | 只改〔文件或功能〕。范围外发现的问题列出来，不要改。 |
| 别搞复杂 | 简单优先（simplicity first） | 用能满足要求的最小改法，不加没用到的抽象。 |
| 新版别推倒重来 | 在前版上升级（product upgrade rule） | 保留现有视觉和主流程，原有功能全部继承，新功能做成可选入口。 |
| 重要决定记下来 | 架构决策记录（ADR） | 写一份 ADR：背景、决定、被否掉的方案、后果。 |

### 验收

| 大白话 | 术语 | 直接这样说 |
|---|---|---|
| 别只说好了，拿证据来 | 实证验收（verify empirically） | Verify empirically：实际运行，给我截图或输出。没验证的部分写明。 |
| 自己打开页面点一遍 | 亲验 | 在浏览器里按用户的走法走一遍〔流程〕。不要点联盟链接，不要在线上提交表单。 |
| 写进去之后再读一次 | 回读 | 写完后回读〔文件／数据／线上页面〕，对照要求逐项核对。 |
| 线上到底更新没有 | 部署核对（deploy verification） | 对比线上内容和仓库 HEAD，确认跑的是最新代码。域名能打开不算。 |
| 上线后快速查一下没挂 | 冒烟测试（smoke test） | 跑冒烟测试：关键页面和接口返回正常。 |
| 修好的别再坏 | 回归测试（regression test） | 先写一个能复现问题的失败测试，再修到通过。 |
| 测试绿了但功能没好 | 假完工 | 这个测试有没有走到真实功能？让它在改坏的代码上失败给我看。 |

### 手机端和界面

| 大白话 | 术语 | 直接这样说 |
|---|---|---|
| 先做手机版 | 移动优先（mobile-first） | 按 320–430px 宽度先设计，再放大到桌面。 |
| 按钮别太小 | 触控目标（touch target） | 可点区域至少 44×44px。 |
| 别被刘海和底部横条挡住 | 安全区（safe area） | 固定的顶栏和底栏加 `env(safe-area-inset-*)`。 |
| 顶栏、侧边抽屉、底部导航 | 导航框架（chrome） | 手机端三件齐全：顶栏、抽屉、底部标签栏。 |
| 白天黑夜两套 | 明暗主题（light/dark）＋设计变量（design tokens） | 两个主题都查对比度，颜色只用项目里的 oklch 变量。 |
| 打开时别闪一下 | 主题闪烁（FOUC） | 首次绘制前就设好主题，不能闪。 |
| 三种语言都要有 | 国际化（i18n）／语言对齐（parity） | 新文案走 i18n 层，en、zh、ko 三份齐全。 |

### 被搜到

| 大白话 | 术语 | 直接这样说 |
|---|---|---|
| 让 Google 看得懂 | SEO | 检查每页的 title、description、canonical、H1、sitemap。 |
| 让 AI 问答能引用我们 | AEO／GEO | 首屏直接给答案和简短 FAQ，更新 `llms.txt`。 |
| 页面一打开源码里就有内容 | 服务端渲染（SSR／SSG） | 标题、答案、FAQ 要出现在首次返回的 HTML 里。 |
| 告诉机器这页是什么 | 结构化数据（JSON-LD） | 加 JSON-LD，字段和页面可见文字一致。 |
| 多语言页面互相指认 | hreflang | 每种语言有自己的网址后才输出 hreflang。 |
| 给爬虫看的和给人看的一样 | 不做伪装（no cloaking） | 用户和爬虫拿同一份 HTML。 |

### 架构和缓存

| 大白话 | 术语 | 直接这样说 |
|---|---|---|
| 后台算好，接口只负责读 | 读写分离（CQRS）／worker-cache 边界 | 计算放 worker 写缓存，API 只读缓存，前端只渲染。 |
| 用户请求时别现去调外部服务 | 请求路径（request path） | 请求路径上不调外部接口，不做实时计算。 |
| 缓存里没有怎么办 | 缓存未命中（cache miss） | 返回明确的缺失或过期状态，不要现算补上。 |
| 数据旧了要让人知道 | 过期标记（stale）／数据时点（as-of） | 显示数据时间；过期就标过期。 |
| 改了内容但页面还是旧的 | 缓存清除（purge／invalidate） | 查清是哪一层缓存，只清改动的那个 URL 或 tag。 |
| 问 AI 之前先查有没有现成答案 | 缓存优先（cache-first before LLM） | 先查缓存，没有才调模型，省钱。 |

### 安全和合规

| 大白话 | 术语 | 直接这样说 |
|---|---|---|
| 报错信息别把密钥带出去 | 脱敏（redaction） | 异常文本先脱敏再记录或返回；优先返回错误码和 id。 |
| 防别人狂刷接口 | 限流（rate limit） | 公开接口加限流、鉴权和输入校验。 |
| 拿不准就别放行 | 失败即关闭（fail-closed） | 校验出错时拒绝执行。 |
| AI 要做危险动作先拦一下 | 执行闸门（execution gate） | 有副作用的操作默认演练模式，人确认后才执行。 |
| 公开前查一遍 | 公开前安全扫描 | 推公开仓库前扫密钥、私有路径和个人信息。 |
| 事实归事实，猜的归猜的 | 事实／推断分开 | 每条标明是事实还是推断，附来源；不给投资建议。 |

### 让 AI 少费上下文

| 大白话 | 术语 | 直接这样说 |
|---|---|---|
| AI 一次能看多少 | 上下文（context window）／token | 只读需要的部分，回我结论，不贴整个文件。 |
| 派活时给够背景就行 | 开工包（brief） | brief 写明：目标、文件范围、验收标准、相关规则。 |
| 能自动查的就别写成文字规定 | 规则转检查（rules as checks） | 把这条规则写成测试或 lint，通过后删掉重复的文字。 |
| 这条规则到底有没有用 | 消融测试（ablation） | 同一任务分别带和不带这条规则各跑几次，盲评结果。 |
| 多开几个 AI 分头做 | 子代理（subagent）／编排（orchestrator） | 开子代理分别做〔任务〕，文件不重叠，主线核对结果。 |

### 发布

| 大白话 | 术语 | 直接这样说 |
|---|---|---|
| 自动跑检查 | 持续集成（CI） | 加 CI：类型检查、测试、构建、依赖审计。 |
| 先看预览别上正式 | 预览部署（preview deploy） | 只做预览，不合并到 main。 |
| 上正式环境 | 生产部署（production） | 合并到 main，确认生产部署完成，给我正式网址。 |
