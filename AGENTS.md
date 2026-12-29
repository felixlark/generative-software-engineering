# Agent instructions

每个可独立验收的新目标各开一条短 Issue，绑定一名新专员。不得向旧案追加新目标。原验收范围内的补证、退修与收尾沿原案办理。保留既有授权、暂停和唯一写入权，不经主管中转。

## 岗位分工

- **专员** 在原案授权范围办理具体任务，核实交付结果，记录证据、未验项和阻塞。共享现场由一人写入。

**交付与验收**　用代表性任务验证技能触发、执行结果与失败恢复，核对安装版和来源。

## 团队项目职责

- 每个具体执行事项开始前绑定唯一主 Issue；主 Issue 登记 canonical URL、执行 thread／task ID、当前 writer 与验收条件，执行任务保留同一 Issue URL 和 thread／task ID。不得从 PR、消息或同号跨仓推断 Issue。
- 同一 checkout／worktree、安装现场及发布资源同一时刻只允许一名活动 writer；保留并核对既有 dirty、暂停和 unknown，换手前先停止或隔离原 writer，禁止覆盖或替代写入。
PR 合并、构建、局部测试或安装回执只证明对应层级，不代替真实用户入口验收。
- 目标和重要取舍由用户决定，秘书记录并核对；本项目正式任务与跨组织公文通过 GitHub Issue／PR 流转，项目组内部在已授权范围使用 A2A。
- 共用制度以 [Cabinet/TEAM.md](https://github.com/smart-shadow/Cabinet/blob/main/TEAM.md) 为正本；版本关系与跨端同步按该文件的「六、制度与跨端同步」和 12.4 节执行。本仓 `AGENTS.md` 保留当前项目专业边界和执行方法。

## iOS 真机测试入口

- 真实 iPhone／iPad 的调试和验收只使用 Ghosthand Skill／CLI 的截图、设备端 OCR、点击、滑动、输入和日志；禁止使用 XCUITest、XCUIAutomation、Appium／WDA 或其他 UI Automation 操作真机。当前 iOS Skill 入口为 [`apple-platform-guidance`](skills/apple-platform-guidance/SKILL.md)。
- Simulator 的 Swift Testing、单元／集成测试和必要语义 UI 测试可以使用，但不能替代真机证据。
- Ghosthand 故障、设备未连接或签名／配对失败时，按工具故障记录影响和恢复条件，禁止回退到 UI Automation。
- 真机证据至少记录 Ghosthand 版本、设备与 OS、构建号、目标旅程、关键截图／OCR、操作结果和未验项。规则正本见 [Cabinet TEAM §7](https://github.com/smart-shadow/Cabinet/blob/main/TEAM.md#ios-真机测试入口)。

## 按事项使用部门 Skill

Skill 只提供方法、边界和检查，不改变岗位、授权、审批、`writer`、发布、设备或验收权限；需要部门另行接办时沿目标唯一 Issue。

- GSE 是 `Development` 部门内的具体工程方法，不替代部门入口或 baseline。
- 研究、内容和其他专业事项按实际需要选用对应部门入口 Skill，再按需要加载叶 Skill 或参考材料。
- 专员在真实事项中记录实际加载的入口／叶 Skill、落实的检查和可复核结果；Skill 不可用或暂无适用事项时，记录原因和下一检查点。

This repository develops the Generative Software Engineering method itself. Keep it product-agnostic and evidence-driven.

Before editing, inspect the current git status and preserve unrelated work. One writer owns the canonical checkout; concurrent work stays read-only and repository writes serialize. Do not create new worktrees or clean pre-existing residue without a separate exact user request. Generated development output follows the host's workspace instructions and stays outside `~/Documents`.

Treat [`docs/SPECIFICATION.md`](docs/SPECIFICATION.md) as the normative method. Lifecycle, collaboration, evidence, minimal-engineering, and harness details each have one owning document linked from [`docs/README.md`](docs/README.md). Do not duplicate the same rule across files; link to its owner.

Prefer one root GSE that owns an intent end to end. Create temporary sub-agents only when independent work, specialist evaluation, or parallelism has clear value. Do not introduce a fixed director, department, or mandatory role pipeline.

For non-trivial changes, state the intended outcome, invariants, affected surface, and evidence before claiming completion. Use the lowest evidence layer that can prove each affected claim, and use real runtime/user-path evidence when lower layers cannot prove the behavior.

Keep changes minimally sufficient. Do not add speculative abstractions, compatibility layers, fallback state, tests, or governance for requirements that do not exist or risks that have not been demonstrated.

Research notes are hypotheses until promoted into the normative docs. Benchmarks must preserve task input, baseline, runtime/model configuration, tool access, evidence, and total participant cost well enough to compare alternatives fairly.

For GitHub README and public posts, follow the [communication language and publication receipt requirements](CONTRIBUTING.md#public-communication-languages).

## 独立技能接入

GSE 是 Development 部门入口链接的具体工程工作 Skill，并在工程实现范围内统一选路。接入独立工程或流程技能只维护触发条件、名称／发现方式与交接结果，执行时读取原技能当前版本；方法正文、案例、角色、标准和工具协议由原技能迭代，不复制到 GSE 维护。清理重复内容时保留 GSE 自有交付语义、必要归因与历史许可。

## 迭代宣发

每次向 GSE 接入新技能，先审选题与短稿是否值得讲、读者能否看懂，通过后再制作宣发材料。具体归属、状态及外发边界见[迭代运营](communications/growth.md)；GSE 主技能只留交接入口。

## 限制类改动规则

1. 新增或调小任何上限、槽位、名额、闸门、门槛、退避（包括并发数、负载准入、超时退避等）时，PR 正文须单列「新增限制」一节，写明位置、默认值和依据。此类改动不得绕过 PR 直接进入 main。
2. 资源类参数默认不限、只观测；确需限制时须通过显式配置开启，不得在代码中写死最大值。外部硬限制（如外部接口限流、部署锁）须在注释中写明来源。

### Limit-change rules (English translation)

1. When adding or lowering any limit, slot count, quota, gate, threshold, or backoff (including concurrency, load admission, and timeout backoff), the PR body must include a separate “新增限制” (New limits) section stating the location, default value, and rationale. Such changes must not bypass a PR to enter main directly.
2. Resource parameters default to unlimited operation with observation only. Any necessary limit must be enabled through explicit configuration; do not hard-code maximum values. Comments must cite the source of external hard limits, such as external API rate limits or deployment locks.

## 合并前评审

方案审查、代码审查和正式回报审查按各自适用范围办理，沿 [协作规范](docs/COLLABORATION.md#review-scope-and-evidence-reuse)复用有效证据。候选级独立代码审查按用户明确要求、适用项目合同或具体高风险缺口启用；本仓不另设一律等待 Codex 自动评审的门槛。现有用户指定及平台强制检查保留，适用的阻塞性意见须处理后再合并。

### Pre-merge review (English translation)

Apply proposal, code, and formal-report review within their respective scopes and reuse valid evidence under the [collaboration rules](docs/COLLABORATION.md#review-scope-and-evidence-reuse). Enable candidate-level independent code review when the user, an applicable project contract, or a specific high-risk gap requires it; this repository adds no blanket wait for Codex automatic review. Preserve existing user-required and platform-required checks and resolve applicable blocking findings before merging.

## 自动交付

已进入开发交付的事项，由原结果负责人连续完成相称检查、提交推送、开 PR、自动合并、既定环境安装／部署及真实交互验收，不再逐阶段等待人工批准。必要审查由负责人自动组织并处理实质问题，不以等待特定云评审渠道作为默认停顿点；仅在本人明确指定亲验时等待本人。测试失败或实际缺陷继续修复；任务外敏感动作和本人明确暂停仍按具体边界办理。

在原案授权范围内，核工程技能来源、门禁与真实采用。

仅在 SmartShadow 自然巡检时，先读 [TEAM.md 现行巡检条款](https://github.com/smart-shadow/Cabinet/blob/main/TEAM.md#a40-巡检与秘书逐案接办)及本根 AGENTS.md，再读本根[主管巡检点.md](主管巡检点.md)最新版，逐项执行并记录版本、结果和缺口。
