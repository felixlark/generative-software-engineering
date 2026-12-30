---
name: generative-software-engineering
description: Development 按需调用的工程方法。适用于跨模块实现、项目级清理、集成与交付。按目标和风险补充验证，复用有效证据，追踪到实际入口。
metadata:
  revision: "2026-12-30.1"
  short-description: Development 的具体工程工作 Skill，按需路由实现门禁与叶技能
---

# GSE 工程工作 Skill

先确认用户要得到什么、授权边界、验收入口和必要证据。方法与工具按实际问题选择。只读请求止于所需结论。小修直接复现、修复、定向检查。复杂改动只补足受影响的合同、审查、回滚和真实验证。

## 工程基线

Development 管部门准入。选用 GSE 实现时，核本插件的 [professional-engineering-baseline](../professional-engineering-baseline/SKILL.md) 及清单，复用部门已核的同版证据，只补差异。插件或内部依赖缺失、过期、哈希不符时报告 `gse-unavailable`、具体路径和原因。保留受影响的高风险检查，独立工作继续。部门基线由 Development 单独核验。

## 按当前问题选路

按[技能路由](references/skill-routing.md)定位当前安装入口，只加载本次实际需要的技能：

- 持续交付、获准巡检或交付后运营按需调用 **software-project-manager**，核对原需求、性能目标和现役用户旅程。
- 单案协作、独立功能并行或发布争用，按需读[交付协调](references/delivery-coordination.md)。其他场景按下列触发条件选择。
- 测试套件较大、重复执行成本明显，或需要判断受影响测试、增量执行和结果复用时，读取[测试执行策略](references/test-execution-strategy.md)：按影响闭包选择测试，只复用输入相同的有效通过证据，并在发布／安装门保留干净全量验证。
- 用户明确要求审查或精简多任务、多 Agent 并行开发治理，尤其是 lane、claim、worktree、合并顺序、分支回收与回滚规约时，调用独立安装的 **parallel-delivery-review**，先核其来源和版本：先识别真实共享写面和运行资源，优先复用现有 trunk、CI、merge queue、contract tests 与按层回滚。
- 决定实现范围、增加机制或验证工作量时，使用 **avoid-overkill** 的工程模式；它也适用于检查 GSE 自身的流程改动。
- 项目级清理、历年计划与专员盘点或跨工作树、构建和安装的断点排查，按技能路由显式调用独立安装的 **housekeeping**。
- 陈旧项目、屎山代码、全面精简或仓库瘦身，使用[旧项目全面清理](references/legacy-project-cleanup.md)，贯通需求、架构、代码、测试和部署；不是只格式化当前代码。
- 故障先用 **systematic-debugging**；需要理解调用链、历史理由或设计模块边界时，选对应 **pstack** 叶技能。
- 拟定或实质修改可执行方案时，按[独立审查](references/independent-review.md)使用当前宿主实际可用的独立评审能力；不得把未安装的固定工具当成已审查，没有独立上下文时如实报告限制。用户明确选择 EGM 或其他完整评审流程时，走对应原技能。
- 用户可见的界面设计、重设计、交互、可用性或无障碍工作，先读取 [UI、UX 与 HCI 选路](references/ui-ux-hci.md)，再按目标端选择视觉、平台和验证入口；不以一套“全端最佳实践”覆盖实际平台约定。
- HTML、CSS 或浏览器端 JavaScript 工作，实施前调用 **modern-web-guidance:modern-web-guidance**；当前代码确需简化时调用 **code-simplifier**。
- macOS、iOS 或其他 Apple 平台的设计、实现、评审、构建、签名或分发工作，实施前调用 **apple-platform-guidance**：先核实际部署目标与 Xcode／SDK，再用 Apple 官方文档和 Xcode MCP 取事实；SwiftUI／AppKit、HIG、沙盒、公证和 App Store 规则不以模型记忆替代。
- 准备宣布完成时，按证据缺口调用 **verification-before-completion**；交付反复中断或提前返回时调用 **end-to-end-delivery**，已获准长周期接续沿 **long-running-delivery**。

这些是场景入口。加载一个技能不要求把整张表执行一遍；同一候选仍有效的检查与审查证据直接复用。依赖的定位、缺失处理及输出衔接统一见路由表，GSE 不保存替代执行副本。

## 执行与完成

每次改动用户界面（含文案、样式和小修），实现后必须按[界面验收](references/ui-ux-hci.md#四实现与验收)在实际运行版本截图、看图做视觉验收并实际操作做交互验收。本人自用验收直接展示原图。缺证或任一项未通过不得报完成。

编辑前核分支、已有改动与实际 writer，遵项目 checkout 政策。共享现场单 writer，未知副作用先对账。沿用已确认的需求、决定、授权和原任务；只问会改变目标、重要取舍或授权的问题。加载技能本身不扩展行动权限。

在授权内实现、验证、集成和交付。选择能覆盖实际失败及受影响行为的最低充分证据；服务、跨端、持久化和界面按真实在用版本与承诺入口验收。构建、安装、健康与业务接受各自举证。项目必需检查保留，相关变化才重验。

尽早集成可审阅、可回滚的完整增量。失败沿根因修复到原始需求满足；准确的外部阻塞记录在原案，继续独立获准工作。保留正常运行状态，汇报变化、验证及实质未完项。规范归[生命周期](https://github.com/felixlark/generative-software-engineering/blob/main/docs/LIFECYCLE.md)、[证据](https://github.com/felixlark/generative-software-engineering/blob/main/docs/EVIDENCE.md)与[最小充分工程](https://github.com/felixlark/generative-software-engineering/blob/main/docs/MINIMAL_SUFFICIENT_ENGINEERING.md)。

## GSE 自身的按需参考

- 方案审查：按上文触发条件读[独立审查](references/independent-review.md)。
- 候选级独立代码审查：用户、项目要求或具体高风险缺口时读同一[独立审查](references/independent-review.md)。
- 界面任务的用户任务、平台分工、视觉主导源与 HCI 验收：[UI、UX 与 HCI 选路](references/ui-ux-hci.md)。
- 多入口验收与项目合同衔接：[项目验收地图](references/project-verification.md)；性能主张：[性能证据](references/performance-evidence.md)。
- 测试选择、增量执行、结果复用和发布级全量边界：[测试执行策略](references/test-execution-strategy.md)。
- 共享交接、增量集成与并行互等：[交付协调](references/delivery-coordination.md)及[解除协调停滞](https://github.com/felixlark/generative-software-engineering/blob/main/docs/COLLABORATION.md#resolve-coordination-stalls)。
- 方法归属、历史来源与维护边界：[方法来源](references/method-sources.md)。
