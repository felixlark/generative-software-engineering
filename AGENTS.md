# Agent instructions

按[团队接单规则](https://github.com/felixlark/smart-shadow/blob/main/TEAM.md#直接交办准入与执行身份绑定)核原案、授权和暂停。独立新目标一案一名新专员，补证退修沿原案。秘书直连专员，决定与成果按原案 C1–C5 读回。跨线程按[角色矩阵](https://github.com/felixlark/smart-shadow/blob/main/TEAM.md#a2a-角色矩阵)优先原生 Queue，忙碌或未知必须排队，仅确认空闲可直接启动。

按事项查[九部门入口速查](https://github.com/felixlark/smart-shadow/blob/main/TEAM.md#项目组采用部门-skill)。工程从 Development 进入，实施前读 professional-engineering-baseline，再按需加载 GSE。各功能独立使用 Codex Worktree 和 PR，仅互斥实际冲突写入。保留在途改动，未知先对账，按授权交付并实测。

涉及 iPhone／iPad 真机时，先读[真机测试与证据](https://github.com/felixlark/smart-shadow/blob/main/TEAM.md#ios-真机测试入口)。真机操作只用 Ghosthand。故障时记录阻塞，入口恢复后仍用 Ghosthand 补验。UI 自动化仅限模拟环境，真机结论须有真实设备证据。

**交付与验收**　用代表性任务验证技能触发、执行结果与失败恢复，核对安装版和来源。

- 专员在真实事项中记录实际加载的入口／叶 Skill、落实的检查和可复核结果；Skill 缺失、加载或使用受阻，或暂无适用事项时，记录原因和下一检查点。

This repository develops the Generative Software Engineering method itself. Keep it product-agnostic and evidence-driven.

Inspect Git status and preserve unrelated changes. Follow [concurrent writers](docs/COLLABORATION.md#concurrent-writers) for independent features. Protect in-flight operations. Keep generated output outside the documents directory and clean up only task-owned resources.

Treat [`docs/SPECIFICATION.md`](docs/SPECIFICATION.md) as the normative method. Lifecycle, collaboration, evidence, minimal-engineering, and harness details each have one owning document linked from [`docs/README.md`](docs/README.md). Do not duplicate the same rule across files; link to its owner.

Prefer one root GSE that owns an intent end to end. Create temporary sub-agents only when independent work, specialist evaluation, or parallelism has clear value. Do not introduce a fixed director, department, or mandatory role pipeline.

For non-trivial changes, state the intended outcome, invariants, affected surface, and evidence before claiming completion. Use the lowest evidence layer that can prove each affected claim, and use real runtime/user-path evidence when lower layers cannot prove the behavior.

Keep changes minimally sufficient. Do not add speculative abstractions, compatibility layers, fallback state, tests, or governance for requirements that do not exist or risks that have not been demonstrated.

Research notes are hypotheses until promoted into the normative docs. Benchmarks must preserve task input, baseline, runtime/model configuration, tool access, evidence, and total participant cost well enough to compare alternatives fairly.

For GitHub README and public posts, follow the [communication language and publication receipt requirements](CONTRIBUTING.md#public-communication-languages).

## 独立技能接入

GSE 是 Development 部门入口链接的具体工程工作 Skill，并在工程实现范围内统一选路。接入独立工程或流程技能只维护触发条件、名称／发现方式与交接结果，执行时读取原技能当前版本；方法正文、案例、角色、标准和工具协议仅由原技能维护。清理重复内容时保留 GSE 自有交付语义、必要归因与历史许可。

## 迭代宣发

每次向 GSE 接入新技能，先审选题与短稿是否值得讲、读者能否看懂，通过后再制作宣发材料。具体归属、状态及外发边界见[迭代运营](communications/growth.md)；GSE 主技能只留交接入口。

## 限制类改动规则

1. 新增或调小任何上限、槽位、名额、闸门、门槛、退避（包括并发数、负载准入、超时退避等）时，PR 正文须单列「新增限制」一节，写明位置、默认值和依据。此类改动仅通过 PR 合并进入 main。
2. 资源类参数默认只观测，保持无上限。确需限制时，必须通过显式配置开启，最大值只从配置读取。外部硬限制（如外部接口限流、部署锁）须在注释中写明来源。

## 合并前评审

方案审查、代码审查和正式回报审查按各自适用范围办理，沿 [协作规范](docs/COLLABORATION.md#review-scope-and-evidence-reuse)复用有效证据。候选级独立代码审查按用户明确要求、适用项目合同或具体高风险缺口启用；Codex 自动评审按本次适用要求办理，其余事项在相应审查完成后直接推进。现有用户指定及平台强制检查保留，适用的阻塞性意见须处理后再合并。

在原案授权范围内，核工程技能来源、门禁与真实采用。

SmartShadow 自然触发本组织巡检时，当轮主管按[主管巡检与上报条件](https://github.com/felixlark/smart-shadow/blob/main/TEAM.md#a40-巡检与秘书逐案接办)履职，逐项核对本根[主管巡检点](#主管巡检点)。

## 主管巡检点

### generative-software-engineering 巡检点

SmartShadow 错峰巡检时，本组织主管按[主管巡检与上报条件](https://github.com/felixlark/smart-shadow/blob/main/TEAM.md#a40-巡检与秘书逐案接办)核对以下专项，在组织内办理、复验并回原案。

#### 专项核查

核技能来源提交与安装版。对照代表任务的触发、执行和失败恢复证据，标出仅安装未调用的入口。
