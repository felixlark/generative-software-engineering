# 工程技能路由与维护归属

GSE 是 Development 部门入口链接的具体工程工作 Skill，在工程实现范围内负责选路、实现门禁、连接产物与完成原始结果。下表按当前决定选择专门技能；方法正文和配套资源由原技能持续维护。

## 定位与调用

1. 先按当前宿主技能目录中的名称和位置取得实际 `SKILL.md`。插件有命名空间时使用完整名称；表中的叶技能也可由已安装的 pstack 根目录定位。只读对应入口，不展开整个技能树。
2. 读取当前入口，沿其合同获取本次必要的参考、角色或工具；保留用户决定、项目控制面、授权及现有有效证据。路径、命名空间、版本和工具参数由实际安装来源解析，GSE 不固定机器路径或插件缓存版本。
3. 插件内 `professional-engineering-baseline` 或其清单异常时记录 `gse-unavailable` 和具体原因，修复并复核受影响的检查。部门基线独立核实。专项工具缺失先走正式修复路径，保留高风险检查，继续其余获准工作。

## 范围与投入

| 何时调用 | 当前技能名 | 交接回 GSE 的结果 |
| --- | --- | --- |
| 选用 GSE 实现时 | 插件内 `professional-engineering-baseline` | 对照已核证据补差异，包括共享合同、审查、来源、回滚和实际交付 |
| 项目级清理、交接盘点，或从历年计划、专员和工作树追查到实际安装的断点 | 独立安装的 [`housekeeping`](https://github.com/felixlark/generative-software-engineering/blob/main/skills/housekeeping/SKILL.md)，按名称显式加载并核版本 | 基线与冲突、逐项处置和读回、恢复验证、实际收益及保留项的责任人与恢复条件 |
| 项目负责人巡办、完整需求持续交付、跨模块协调或交付后运营 | `software-project-manager` | 需求与功能/性能验收差距、原owner的近期成果和依赖处置、必要用户决定及真实运行/交付证据 |
| 用户明确要求审查或设计多任务／多 Agent 并行开发治理，或精简 lane、claim、worktree、分支回收与回滚规约 | 独立安装的 `parallel-delivery-review`（另核版本） | 实际冲突面、保留或删除的协调机制、最小隔离、集成与按层回滚方案及相称证据 |
| 确定实现范围、增加抽象／回退／测试或检查流程成本时 | `avoid-overkill`，工程模式 | 与当前结果和证据相称的变更、验证范围及停止条件 |
| 测试套件较大、重复执行成本明显，或需要判断受影响测试、结果缓存与发布级全量边界 | GSE 自有[测试执行策略](test-execution-strategy.md)，不是额外 Skill | 影响闭包、选定测试、可复用证据、失效检查、完整套件时机和未覆盖项 |
| 修改代码后确有复杂、难读的局部实现 | `code-simplifier` | 本次范围内的行为保持型简化与受影响验证 |

明确要求陈旧项目／屎山代码全面清理时，沿 GSE 自有的[清理工作流](legacy-project-cleanup.md)串联这些技能及下方影响分析、审查与交付入口。它拥有跨产物清理合同和证据账，不复制各技能的方法正文，也不要求执行全部工程技能。

avoid-overkill 的案例和写作模式继续由它维护；纯论文写作走原写作技能入口，GSE 不接管该工作流。

## 理解、调试与设计

pstack 是 Lauren Tan 的工程技能工具集。按实际安装目录读取需要的叶技能；无需先启动其总控、面板或整套模式。

| 何时调用 | 当前技能名 | 交接回 GSE 的结果 |
| --- | --- | --- |
| 行为／调用链不清楚 | `how`（pstack） | 带当前源码或运行依据的解释 |
| 历史理由或归属会影响当前选择 | `why`（pstack） | 已核来源的设计理由与未知项 |
| 故障原因不明或原问题复现 | `systematic-debugging` | 根因依据、修复及原失败路径验证 |
| 存在重要模块／接口／类型取舍 | `architect`（pstack） | 调用者用法、边界与选定设计 |
| 接口、协议、持久化或共享状态变化，安全前提未证实 | `blast-radius`（pstack） | 关键事实、真实消费者及影响证据 |
| 多个真实用户入口，验收方法需要形成可复用地图 | `create-verification-skill` / `maintain-verification-skill`（pstack） | 项目自身维护的验收入口及实际覆盖 |
| 同类错误复发，确需固化经验 | `correct` / `principle-encode-lessons-in-structure`（pstack） | 落在项目归属处的修复或可执行反馈 |
| 根据性能数字选型或声称改进 | `benchmark-checklist`（pstack） | 可比条件、正确性与测量结论 |

## 方案审查

方案审查使用 GSE 的[独立审查](independent-review.md)入口，由方案作者之外的独立上下文检查拟议思路、约束、执行准备和可观察验收。按当前宿主实际可用的能力选择评审方式；EGM 是用户明确选择或当前已实际安装时的一种实现，不是默认依赖。

| 何时调用 | 当前技能名 | 交接回 GSE 的结果 |
| --- | --- | --- |
| 新拟或实质修改可执行方案，且非明确小修／格式调整 | GSE [独立审查](independent-review.md)；当前宿主可用的独立评审能力（如已安装的 EGM） | 实际完成的独立审查、裁决、修订与未解决项 |
| 用户明确要互动构思、分节起草或完整评审／迭代流程 | `egm:egm-brainstorm` / `egm:egm-draft` / `egm:egm-review` / `egm:egm-review-loop`，按请求选择 | 原技能定义的产物与实际完成状态 |

审查输入、证据和裁决统一按[独立审查](independent-review.md)。用户明确选择 EGM 时，其人数、标准、角色文件、复审和收敛条件从对应 EGM 当前技能读取；本入口不维护第二份协议。方案审查与候选代码审查按[各自范围](https://github.com/felixlark/generative-software-engineering/blob/main/docs/COLLABORATION.md#review-scope-and-evidence-reuse)取证。

## UI、UX 与 HCI

界面任务先读 [UI、UX 与 HCI 选路](ui-ux-hci.md)，确认实际平台、既有设计系统和最少设计合同，再按下表加载当前所需入口。单纯使用视觉技能不替代平台官方规范、真实运行或用户研究。

| 何时调用 | 当前技能名 | 交接回 GSE 的结果 |
| --- | --- | --- |
| 用户可见界面的设计、重设计、批评、审计、打磨、动效或关键状态 | `impeccable`；先核实际安装版本与平台配置 | 用户任务与交互判断、视觉主导源、关键状态和渲染后证据 |
| HTML、CSS、浏览器端 JavaScript 或 Web 界面的平台行为 | `modern-web-guidance:modern-web-guidance` | 当前 Web 指南、采用情况、兼容回退和实际运行结果 |
| macOS、iOS、iPadOS 或其他 Apple 平台的界面设计与实现 | `apple-platform-guidance`；按需调用 Xcode 导出的 `swiftui-specialist`、`app-resizability` 等叶技能 | 实际部署目标、HIG／API 依据、构建与目标设备或模拟器证据 |
| Android、Expo／React Native、Flutter 界面出现实际项目需求 | 对应官方技能仅在其当前安装入口和版本匹配时使用；否则记录缺口并依官方平台规范继续 | 目标端工具链、实际设备或模拟器运行、平台差异和未验项 |
| 有正式 Figma 或组件库设计源 | 使用实际安装的 Figma 连接器／实现技能 | 设计节点、组件映射、权限边界和运行后的界面 |

## 平台、验证与持续交付

| 何时调用 | 当前技能名 | 交接回 GSE 的结果 |
| --- | --- | --- |
| macOS、iOS、iPadOS 或其他 Apple 平台的实现、评审、调试、构建、签名、公证或分发 | `apple-platform-guidance`；按需调用 Apple 从 Xcode 导出的 `swiftui-specialist`、`xctrace`、`modernize-tests` 等叶技能和 Xcode MCP `DocumentationSearch` | 实际部署目标、Xcode／SDK、官方文档链接与访问时间、采用的公开 API、构建／测试／运行证据和未验项 |
| 本机 Chrome 已解压扩展更新、重载、换加载目录或回滚 | [`chrome-extension-update`](https://github.com/felixlark/generative-software-engineering/blob/main/skills/chrome-extension-update/SKILL.md) | OCU 实际加载路径、版本、ID、启用状态及受影响页面读回 |
| 生成或实质修改 Codex 技能 | `skill-creator` | 作用域清楚的技能及适用的检查结果 |
| 准备声称完成，但候选与真实结果的证据尚需核对 | `verification-before-completion` | 与候选和声明绑定的完成证据及真实缺口 |
| 反复工具故障、临时恢复后复发、验收缺口或提前返回 | `end-to-end-delivery` | 执行链恢复和原始结果的完成证据 |
| 已获准长周期开发或接续 | `long-running-delivery` | 沿原任务保持的进度、交接与交付结果 |

## GSE 宣发审阅

| 何时调用 | 当前技能名 | 交接回 GSE 的结果 |
| --- | --- | --- |
| GSE 选题与短稿已写出，尚未翻译或做图时 | `copy-editing`（[Corey Haines / marketingskills](https://github.com/coreyhaines31/marketingskills/tree/main/skills/copy-editing)） | 是否值得讲、目标读者是否能看懂，以及必要修改；衔接归[迭代宣发](https://github.com/felixlark/generative-software-engineering/blob/main/communications/growth.md) |

## 今后接入新技能

先查原技能是否已覆盖当前问题。接入只增加必要触发、名称／发现方式及返回产物；改进专门方法时改其自身归属。技能各自更新，调用方读取当前版本。这里不设更新定时器，也不承诺替来源自动升级。

历史归因与保留许可见[方法来源](method-sources.md)。GSE 自有规范继续维护结果责任、交付与证据语义。

新技能接入交付时，将新增能力、用途、典型案例、预期效果和实际证据交给[迭代宣发入口](https://github.com/felixlark/generative-software-engineering/blob/main/communications/growth.md)先审选题和短稿，通过后再生成对应内容包；具体生产与运营方法继续使用各自技能。
