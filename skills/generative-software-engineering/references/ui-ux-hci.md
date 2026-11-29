# UI、UX 与 HCI 选路

当改动影响用户可见的信息结构、布局、视觉层级、文案、输入方式、焦点、键盘或触控、辅助技术、动效或关键状态时，先读取本参考。纯后端、脚本或视觉与交互不变的改动不因本参考增加界面流程。

目标是让用户任务可完成、当前平台行为可信、关键异常可恢复，并让实现结果经过真实入口检查。视觉方法、平台规范和运行工具各司其职；加载多份重叠的视觉指南不等于提高质量。

## 一、先定实际平台与现有约定

读取项目源码和配置，确认目标端、技术栈、最低系统或浏览器、现有组件、设计 token、产品文案和验收入口。不要从仓库名、截图或当前开发机推断目标端。保留既有实现栈和兼容承诺，不因技能推荐迁移框架、最低系统版本或设计体系。

同一产品可以同时包含 Web 表面和原生外壳。Electron、Tauri、Mac Catalyst、React Native、Expo 与 Flutter 都要分别核清交互由哪一层实现，并以实际运行目标取证；一个平台的通过不能替代另一个平台。

## 二、分层选择来源

| 层或目标端 | 主入口 | 按需补充 | 回到 GSE 的结果 |
| --- | --- | --- | --- |
| 全端 UX/HCI | `impeccable` 的相关方法读取当前版本 | NN/g 可用性启发式、真实用户任务与现有产品资料；AI 界面按需读 Microsoft HAX | 用户任务、信息结构、关键状态、取消／撤销、错误恢复与待验假设 |
| Web 视觉与交互 | `impeccable` | 项目现有设计系统；WCAG 2.2、ARIA APG 与项目无障碍工具 | 可运行表面、真实内容和状态、键盘／焦点、不同尺寸与主题的验证 |
| Web 平台规范 | `modern-web-guidance:modern-web-guidance` | 已安装且适用的 Web 规则审查技能 | 采用的当前平台指南、兼容回退和实际运行结果 |
| React／Next.js 实现质量 | 项目框架约定 | `vercel-*` 技能仅在当前安装且版本匹配时使用 | 正确渲染、数据流、性能与组件边界；不把框架技能当视觉方法 |
| macOS、iOS、iPadOS | `apple-platform-guidance` | Apple Xcode 导出的 `swiftui-specialist`、`app-resizability`、当前 API 迁移叶技能；需要时用 `xctrace` | HIG／API 依据、部署目标、实际构建与设备／模拟器证据 |
| Android／Compose | `impeccable` 的 Android 方法 | Google `android/skills` 的当前安装入口；Material 3 与 Android 无障碍官方规范 | 正确构建、设备或模拟器运行、TalkBack、字体缩放和多窗口证据 |
| React Native／Expo | `impeccable` 的 iOS／Android 与 `adaptive` 方法 | Expo 官方技能、`vercel-react-native-skills`；仅在当前已安装且 SDK 匹配时使用 | iOS 与 Android 分别运行和取证；Web 只证明对应 Web 实现 |
| Flutter | `impeccable` 的 iOS／Android 与 `adaptive` 方法 | Flutter 官方 agent-plugins、Dart／Flutter 工具链 | 响应式布局、键鼠／触控、semantics 与目标端实际运行 |
| 设计稿到代码 | 有正式设计源时使用实际 Figma 连接器或实现技能 | 现有组件库、token 和代码连接配置 | 设计节点、组件映射、权限来源和运行后的实际界面 |

`impeccable` 是视觉与设计审查入口，不是用户研究证据，也不替代平台规范。平台技能与它冲突时，当前平台官方规范优先；例如触控目标、系统导航、焦点和辅助技术按目标平台当前官方页面核对，不把某个社区数值套到所有端。

第三方平台技能未安装时，先沿其正式维护源评估安装和版本；没有实际项目需求就只登记路由，不为此安装整套工具链。工具包存在也不证明设备、模拟器、账号或 SDK 可用。缺少必需入口时说明准确缺口，继续可独立完成的实现或分析，不伪造运行证据。

## 三、最少设计合同

非平凡的界面变更在编辑前只用现有项目记录保存必要内容，不另建状态库：

1. 目标用户和任务，入口、成功条件与重要对象；事实和假设分开。
2. 受影响的正常、空、加载、部分失败、错误、禁用和恢复状态。
3. 输入方式与平台差异，包括键盘、指针、触控、窗口变化、字体缩放、减少动态和辅助技术。
4. 本次视觉主导源、平台规范源与既有设计系统；明确哪一份拥有冲突裁决。
5. 可实际运行的验收入口、目标环境和未覆盖项。

简单文案修正或不改变行为的局部微调按影响裁剪，不机械生成五段式文档。只有资料、启发式判断和真实用户测试能够证明的结论分别记录。

## 四、实现与验收

- 在一个真实产品表面完成用户任务，不创建三套只用于展示技能无关内容的应用。
- Web 检查真实内容、窄宽与宽屏、键盘路径、焦点、缩放与受影响主题；原生检查目标设备类别、系统导航、辅助技术、字体缩放、外观与窗口适配。
- 截图、自动扫描和构建成功只证明各自覆盖的层；用户任务完成、交互恢复和无障碍路径需要可复核的操作证据。
- 纯后端或脚本任务不启动 UI 全套流程。界面技能加载本身不扩大设备、账号、发布或数据权限。
- 结束报告写清候选、技能组合、实际运行的平台与版本、结果和仍待验项；条件不一致时不做因果效果排名。

## 五、当前官方依据

- [Apple Human Interface Guidelines](https://developer.apple.com/design/human-interface-guidelines/)
- [Material Design 3](https://m3.material.io/)
- [WCAG 2.2](https://www.w3.org/TR/WCAG22/) 与 [ARIA Authoring Practices](https://www.w3.org/WAI/ARIA/apg/)
- [NN/g usability heuristics](https://www.nngroup.com/articles/ten-usability-heuristics/)
- [Microsoft HAX](https://www.microsoft.com/en-us/haxtoolkit/ai-guidelines/)

