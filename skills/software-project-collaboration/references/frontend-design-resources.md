# 前端设计资源：选择、适配与验收

仅在需要设计方向、组件选型、动效或前端质量方法时读取。日常小修继续使用项目既有实现；本文件不是默认安装清单。

## 目录

- [来源与证据范围](#来源与证据范围)
- [先做适配决定](#先做适配决定)
- [四项设计方法](#四项设计方法)
- [十项设计与实现资源](#十项设计与实现资源)
- [三项动效与验收资源](#三项动效与验收资源)
- [从资源到可验收结果](#从资源到可验收结果)
- [多人和多 agent 共用设计依据](#多人和多-agent-共用设计依据)
- [官方快照与许可](#官方快照与许可)

## 来源与证据范围

核查日期：2026-12-02（Asia/Shanghai）。线索来自 [Leo 的 X 帖子](https://x.com/double_burger_2/status/2127367679514394754)。本次未能直接取得原帖，通过注明相同原帖 ID 的 [公开转载](https://meppp.com/entry/edc8c37e-a662-424a-a6ae-b55ac3fe1973/)识别 17 项资源；未核验视频、评论及完整讨论，不据此声称覆盖整个讨论串。

转载只用于发现候选。下面的技术与许可判断另查官方仓库/文档，完整提交见末表。星数、效果排名、“全部配齐”等宣传判断不作为采用理由。
本次只读核查并重新归纳方法，未复制上游 prompt、源码、媒体、组件或运行器，未安装并运行这 17 项资源；不据此声称宿主兼容或业务效果已实测。

**研究提交不是推荐安装版本。** 其中 Penpot 默认分支为 develop、Storybook 为 next；实际接入使用项目锁文件和核验后的对应版本。在线文档会变化，API 示例只在所核版本条件下成立。

## 先做适配决定

1. 识别页面任务、使用频率、目标设备、现有框架/锁文件、设计 token、公共组件与已确认决定。
2. 区分需求：缺设计依据、缺组件能力、缺状态表达，还是缺验证证据。不要用换主题解决数据状态错误。
3. 能用已有组件/CSS/框架能力完成时先复用；需要新资源时说明具体缺口、框架与版本、重叠能力、维护者和验证方式。
4. 新页面先贯通代表旅程与关键状态，再扩展同类页面；营销、操作、阅读页面采用各自适当的信息密度和表现强度。
5. 外部 skill 只承担选定的专项职责。沿用一个任务主持者和已有 spec，不默认导入其 hooks、CLI、代理拓扑或权限约定。
6. 小改动用短任务记录；跨组件、长期或难以回退的设计/依赖决定再写 ADR。已有设计文件或规范继续作为主记录。

## 四项设计方法

| 资源 | 采用的方法 | 调整与不默认采用 |
| --- | --- | --- |
| UI UX Pro Max | 按页面目标和实际技术栈查相关建议；先解决具体问题，区分公共基线与页面例外 | 建议需核相关性；不重复创建全局 token 规范，不默认装其 CLI/数据集，不将移动端尺寸原样设成所有 Web 门禁 |
| Taste Skill | 先核真实用户、内容和主动作；统一视觉方向，检查实际页面与视口，标清占位素材 | 当前工具包偏展示网站；不继承固定一屏一节、颜色禁令、强制动效、特定浏览器脚本和 Stop hook。真实客户、评价、价格和指标须有来源 |
| Impeccable | 根据页面任务选择设计/审查/文案/状态方法；从已有 token、组件与渲染结果提取依据；分别看行为、机械检查和视觉判断 | 不固定上游 schema、引擎或 hook，不要求每次双 agent/提问收尾，不把上游关于 Codex 权限的自述当本宿主规则；审美 detector 不替代验收 |
| Emil Kowalski skills | 先判断动效目的与频率；检查中断、取消、卸载、焦点和减少动态效果；用户纠正写回有来源的设计决定 | 不照搬固定时长/缩放、库偏好和绝对禁令。移除动效须处理隐藏初始态/结束回调；局部偏好不自动推广为全局规则 |

以上是本套针对协作项目的采用判断，不表示执行了原 skill。上游精确入口：[UI UX Pro Max](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill/blob/a242a3ed43da69dd0bcf265f54a6082111ec1988/.claude/skills/ui-ux-pro-max/SKILL.md)、[Taste](https://github.com/Leonxlnx/taste-skill/blob/952435f63acece7d2fcb4b4d3c1786c1c43603e0/skills/taste-skill/SKILL.md)、[Impeccable](https://github.com/pbakaus/impeccable/blob/b5394650b94dbf5e6d03baa8765070bff6aa8d86/.agents/skills/impeccable/SKILL.md)、[Emil 设计工程](https://github.com/emilkowalski/skills/blob/cdc447ac47ade70daa931b5134a56f9ba0b26e95/skills/emil-design-eng/SKILL.md)与[设计经验记录](https://github.com/emilkowalski/skills/blob/cdc447ac47ade70daa931b5134a56f9ba0b26e95/skills/learn-taste/SKILL.md)。

## 十项设计与实现资源

| 资源与类型 | 何时评估 | 框架、维护与验收边界 |
| --- | --- | --- |
| Penpot：设计协作平台 | 确有开放格式、自托管设计、tokens 与设计交付需求 | 设计与实现框架分离；inspect/导出不等于可运行应用，仍需路由、权限、真实数据和响应式验收。已有有效设计来源不必替换 |
| shadcn/ui：组件源码分发 | React 项目需要可维护的本地组件源码 | 保存来源版本、registry、基础库与本地差异，项目负责维护。当前 Base UI/Radix/React Aria 路线按实际选择；社区 Vue 移植单独核验 |
| Tailwind CSS：CSS 工具 | 项目已使用，或新项目明确采用且构建/浏览器约束匹配 | 不提供完整业务组件或设计系统；核主版本、样式入口、reset/preflight、token 和浏览器支持，不混用 v3/v4 配置，也不为样例强制升级 |
| Radix Primitives：React 交互原语 | React 组件层需要对话框/菜单等基础交互，或已经采用 | 先复用公共封装，核应用标签、焦点恢复、键盘与嵌套弹层；不要再建重复 portal/focus 系统。与 shadcn 当前选定基础对齐 |
| Lucide：多框架 SVG 图标 | 项目缺少所需统一图标，或延续现有 Lucide | 核对应版本适配包，保持尺寸/描边/语义；图标按钮有可访问名称，装饰图标不重复朗读。按需打包，离线环境使用本地资产 |
| Magic UI：React 动效组件 | 展示/品牌页面确有相应效果且栈适配 | 逐项审源码、样式、依赖与来源；复制后负责维护，验减少动态效果/设备性能/首屏。管理页不默认加装饰动画；开源仓库不涵盖所有 Pro 内容 |
| Floating UI：跨平台浮层定位 | 既有组件库不能覆盖的 tooltip/popover/编辑器定位 | 有 DOM、Vue、React 等适配；定位计算不自动提供完整 ARIA/键盘/focus/dismiss。验滚动裁切、portal、缩放、resize 与卸载，避免重复监听 |
| Sonner：React toast | React 产品确实缺统一短时反馈且事件适合 toast | Vue/Naive UI 先用已有 message/notification；统一宿主与去重。toast 不作为表单错误、重要结果或长任务状态的唯一载体；请求发出不等于保存成功 |
| dnd-kit：拖放/排序基础 | 真实需求包含排序、跨容器移动或拖放编辑 | 当前已有 TypeScript/DOM 与 React/Vue/Svelte/Solid 适配；旧 React 包与新路线分开。验稳定 ID、取消、键盘/触摸、滚动和虚拟列表；持久化、冲突、权限由业务层解决 |
| Recharts：React 图表 | React 项目需产品图表且已有体系未覆盖 | Vue 先复用现有图表。核指标口径、单位、聚合、时间、空值/零、容器尺寸及文本替代；图能渲染不证明结论正确 |

需要接入时查对应官方说明：[Penpot 布局](https://help.penpot.app/user-guide/designing/flexible-layouts/)、[shadcn 组件源码责任](https://ui.shadcn.com/docs)、[Tailwind 升级指南](https://tailwindcss.com/docs/upgrade-guide)、[Radix 介绍](https://www.radix-ui.com/primitives/docs/overview/introduction)、[Lucide 许可](https://lucide.dev/license)、[Magic UI 安装](https://magicui.design/docs/installation)、[Floating UI Vue](https://floating-ui.com/docs/vue)、[Sonner](https://sonner.emilkowal.ski/getting-started)、[Recharts](https://recharts.github.io)。

两项时效性修正：

- [shadcn 2026-07 公告](https://ui.shadcn.com/docs/changelog/2026-07-base-ui-default)将 Base UI 设为新项目默认，继续支持 Radix；另有 [React Aria 基础](https://ui.shadcn.com/docs/changelog/2026-07-react-aria)。官网默认变化不要求现有项目迁移。
- [dnd-kit Vue 快速开始](https://dndkit.com/vue/quickstart/)在核查时要求 Vue 3.5+。旧 `@dnd-kit/core` / `sortable` / `utilities` 与新的多框架包不能混搭 API；按 [迁移文档](https://dndkit.com/react/guides/migration/)和项目锁定版本判断，不自动升级框架。

## 三项动效与验收资源

| 资源 | 采用方法 | 不应推导的结论 |
| --- | --- | --- |
| Motion | 为需要的动效规定触发、目的、终态、中断、减少动态效果与生命周期；先评估现有 CSS/框架过渡 | 安装库不保证可访问性或流畅。Vue/React/JS API 分开，已有简单过渡不必换库 |
| Storybook | 已有组件目录或复用/多状态复杂度足够时，用受控 props/context 与交互复现相关状态 | 不要求小页面新建 Storybook；story、MSW、自动 a11y 不能证明真实身份/存储或完整可访问性。预览沿用应用主题、字体、语言与插件 |
| Playwright | 语义定位、自动等待、可重试业务断言；按风险走真实用户路径，保留必要失败证据 | 能点击不等于业务完成；响应替换不能证明真实后端；截图不是保存证据，不用强制点击/固定等待掩盖缺陷 |

具体核查点：

- [Motion Vue 配置](https://motion.dev/docs/vue-motion-config)使用 `motion-v`；核查时 `reducedMotion` 默认 `never`，选择 `user` 才遵循设备偏好，且 transform/layout 与 opacity/backgroundColor 的处理不同。须观察实际效果，不将“启用减少动态效果”当全部动画已停。
- [Motion 性能](https://motion.dev/docs/performance)与 [Vue KeepAlive](https://vuejs.org/guide/built-ins/keep-alive.html#lifecycle-of-cached-instance)：按真实设备检查成本；unmount 清理不能自动覆盖缓存停用。
- [Storybook Vue/Vite](https://storybook.js.org/docs/get-started/frameworks/vue3-vite)与[交互测试](https://storybook.js.org/docs/writing-tests/interaction-testing)：复用现有环境，对照项目版本，不因当前官网版本强推升级。
- [Storybook a11y](https://storybook.js.org/docs/writing-tests/accessibility-testing)：核查时，使用 Vitest addon 运行测试时，`parameters.a11y.test = 'error'` 会使可访问性违规导致测试失败；`todo` 仅在 Storybook UI 中警告，CI 不产生相应错误或警告。Incomplete 需要人工确认；面板有结果不等于 CI 门禁生效。
- [Playwright 可交互条件](https://playwright.dev/docs/actionability)把 `opacity: 0` 也视为 visible；因此 `toBeVisible()` 不单独证明视觉可读。[可重试断言](https://playwright.dev/docs/test-assertions)应等待真实预期状态。
- [视觉比较](https://playwright.dev/docs/test-snapshots)依赖环境；基线记录浏览器/OS/字体/主题/窗口/数据/动画策略，解释差异再更新。[响应模拟](https://playwright.dev/docs/mock)明确哪些真实调用被替换；失败 [trace](https://playwright.dev/docs/trace-viewer)保留范围沿用项目策略，不为取证偷偷增加重试。

## 从资源到可验收结果

1. 在现有规格或 [UI 设计简报](../assets/templates/ui-design-brief.md)中写用户目标、基线和本次决定；以真实中文长度、数据和错误语义设计，不编造客户案例与指标。
2. 将代表旅程拆成相关状态：加载、空、错误、无权限、部分完成、保存与刷新分别处理；`0`、`false` 和缺省有不同含义。
3. 实现统一的字体/颜色/间距/控件层级，并验证滚动、窄窗口、长内容、键盘/触摸和焦点。已有品牌色或字体不因社区审美禁令而被替换。
4. 动效服务于状态理解；快速开关、中断、离开页面和减少动态效果后，内容、焦点和按钮仍可用。保存成功与动画完成各有自己的判断。
5. 组件层复现难遇状态，真实浏览器与服务检查保存/回读等旅程；分别记录证据。图表、浮层、通知、拖拽仅验本次涉及的行为。
6. 按 [UI 验收模板](../assets/templates/ui-acceptance.md)留下实际观察、失败/阻塞和未运行项。没有相关工具或环境时明确范围，不添加空洞测试、不把计划写成通过。

[Vue 工作台合成示例](../assets/examples/frontend-resource-selection.md)展示从选型到协作交接；具体业务规则仍以目标项目为准。

## 多人和多 agent 共用设计依据

沿用已有 spec、设计文件、组件目录与 [共享信息索引](agent-communication-and-project-memory.md)，集中引用框架/版本、基础组件、token、图标/通知/图表/动效入口与接口合同，不复制成每个 agent 一份。

| 变更 | 责任与传递内容 |
| --- | --- |
| 新增库、registry 或基础组件 | 组件维护者记录来源/版本、重叠与维护方式；任务卡引用已选路线，工作者不各自装一套 |
| 改全局 token、provider 或公共 API | 指定维护者与集成人，告知受影响页面/agent 和修订，合并后核共同候选 |
| 用户纠正与设计例外 | 附来源、适用页面、原因、实现位置和基线；维护者核实后更新主记录，保留取代关系 |
| 独立设计复核 | 提供任务、原始页面/候选与约束，避免预灌成功结论；区分已证实缺陷、待验证项和审美建议，可零发现 |
| 跨宿主交接 | 传决定修订、补丁/提交、实际证据、未决项和责任；旧截图与迟到建议不覆盖新合同 |

集成时查重复 toast 宿主、provider、重叠 UI 基础和全局样式冲突。消息收到、决定接受、代码集成和验收通过分别记录；具体机制复用现有 [通信协议](agent-communication-and-project-memory.md)和[工作流治理](workflow-governance.md)。

## 官方快照与许可

下表固定研究时读取的仓库内容；链接中的完整 SHA 可复核来源。许可列描述该快照根文件，不为第三方资产、插件或商业产品作一揽子授权。本套原创内容的 MIT 不改变任何上游许可。

| 项目 | 默认分支 / 完整提交 | 官方入口 | 许可文件 |
| --- | --- | --- | --- |
| UI UX Pro Max | main / `a242a3ed43da69dd0bcf265f54a6082111ec1988` | [README](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill/blob/a242a3ed43da69dd0bcf265f54a6082111ec1988/README.md) | [MIT](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill/blob/a242a3ed43da69dd0bcf265f54a6082111ec1988/LICENSE) |
| Taste Skill | main / `952435f63acece7d2fcb4b4d3c1786c1c43603e0` | [README](https://github.com/Leonxlnx/taste-skill/blob/952435f63acece7d2fcb4b4d3c1786c1c43603e0/README.md) | [MIT](https://github.com/Leonxlnx/taste-skill/blob/952435f63acece7d2fcb4b4d3c1786c1c43603e0/LICENSE) |
| Impeccable | main / `b5394650b94dbf5e6d03baa8765070bff6aa8d86` | [README](https://github.com/pbakaus/impeccable/blob/b5394650b94dbf5e6d03baa8765070bff6aa8d86/README.md) | [Apache-2.0](https://github.com/pbakaus/impeccable/blob/b5394650b94dbf5e6d03baa8765070bff6aa8d86/LICENSE) |
| Emil skills | main / `cdc447ac47ade70daa931b5134a56f9ba0b26e95` | [README](https://github.com/emilkowalski/skills/blob/cdc447ac47ade70daa931b5134a56f9ba0b26e95/README.md) | [MIT](https://github.com/emilkowalski/skills/blob/cdc447ac47ade70daa931b5134a56f9ba0b26e95/LICENSE) |
| Penpot | develop / `f209db9193926c55c9521ba91c65a327c6e52c94` | [README](https://github.com/penpot/penpot/blob/f209db9193926c55c9521ba91c65a327c6e52c94/README.md) | [MPL-2.0](https://github.com/penpot/penpot/blob/f209db9193926c55c9521ba91c65a327c6e52c94/LICENSE) |
| shadcn/ui | main / `c1ead5c92572ce6e95dc7bb3221feaf2b3aa59a7` | [README](https://github.com/shadcn-ui/ui/blob/c1ead5c92572ce6e95dc7bb3221feaf2b3aa59a7/README.md) | [MIT](https://github.com/shadcn-ui/ui/blob/c1ead5c92572ce6e95dc7bb3221feaf2b3aa59a7/LICENSE.md) |
| Tailwind CSS | main / `f95406ebb8d9c53d377e0ebb5467c318704c93cf` | [README](https://github.com/tailwindlabs/tailwindcss/blob/f95406ebb8d9c53d377e0ebb5467c318704c93cf/README.md) | [MIT](https://github.com/tailwindlabs/tailwindcss/blob/f95406ebb8d9c53d377e0ebb5467c318704c93cf/LICENSE) |
| Radix Primitives | main / `eb3a2b7091293e27df8f9ba906632d8daa3d81a3` | [README](https://github.com/radix-ui/primitives/blob/eb3a2b7091293e27df8f9ba906632d8daa3d81a3/README.md) | [MIT](https://github.com/radix-ui/primitives/blob/eb3a2b7091293e27df8f9ba906632d8daa3d81a3/LICENSE) |
| Lucide | main / `25d9ddaa0cd6311a76693a77733a1d359231d30c` | [README](https://github.com/lucide-icons/lucide/blob/25d9ddaa0cd6311a76693a77733a1d359231d30c/README.md) | [ISC + 指定派生图标 MIT](https://github.com/lucide-icons/lucide/blob/25d9ddaa0cd6311a76693a77733a1d359231d30c/LICENSE) |
| Motion | main / `6390e6d2ddde40128258aaa0499587505f008f1e` | [README](https://github.com/motiondivision/motion/blob/6390e6d2ddde40128258aaa0499587505f008f1e/README.md) | [MIT](https://github.com/motiondivision/motion/blob/6390e6d2ddde40128258aaa0499587505f008f1e/LICENSE.md) |
| Magic UI | main / `2ef6969696aa8ddea19dbaf9a77536285e318694` | [README](https://github.com/magicuidesign/magicui/blob/2ef6969696aa8ddea19dbaf9a77536285e318694/README.md) | [MIT](https://github.com/magicuidesign/magicui/blob/2ef6969696aa8ddea19dbaf9a77536285e318694/LICENSE.md) |
| Floating UI | master / `c3042f1f37d96dfadff1d8894daa31e120d89ed4` | [README](https://github.com/floating-ui/floating-ui/blob/c3042f1f37d96dfadff1d8894daa31e120d89ed4/README.md) | [MIT](https://github.com/floating-ui/floating-ui/blob/c3042f1f37d96dfadff1d8894daa31e120d89ed4/LICENSE) |
| Sonner | main / `8e4662b39255120b62138312058f5d77c0139a5e` | [README](https://github.com/emilkowalski/sonner/blob/8e4662b39255120b62138312058f5d77c0139a5e/README.md) | [MIT](https://github.com/emilkowalski/sonner/blob/8e4662b39255120b62138312058f5d77c0139a5e/LICENSE.md) |
| dnd-kit | main / `ccaf3d583903a5d0b68616310a24aec891ee0d69` | [README](https://github.com/clauderic/dnd-kit/blob/ccaf3d583903a5d0b68616310a24aec891ee0d69/README.md) | [MIT](https://github.com/clauderic/dnd-kit/blob/ccaf3d583903a5d0b68616310a24aec891ee0d69/LICENSE) |
| Recharts | main / `54b201206a508ae730f646f40cd59e1c89f71c43` | [README](https://github.com/recharts/recharts/blob/54b201206a508ae730f646f40cd59e1c89f71c43/README.md) | [MIT](https://github.com/recharts/recharts/blob/54b201206a508ae730f646f40cd59e1c89f71c43/LICENSE) |
| Storybook | next / `74aae49eaef9e23ef922c07fc62bd6c1219c9719` | [README](https://github.com/storybookjs/storybook/blob/74aae49eaef9e23ef922c07fc62bd6c1219c9719/README.md) | [MIT](https://github.com/storybookjs/storybook/blob/74aae49eaef9e23ef922c07fc62bd6c1219c9719/LICENSE) |
| Playwright | main / `469ba81b64feb6da82d3e4ecbc2d0435c84f98f4` | [README](https://github.com/microsoft/playwright/blob/469ba81b64feb6da82d3e4ecbc2d0435c84f98f4/README.md) | [Apache-2.0](https://github.com/microsoft/playwright/blob/469ba81b64feb6da82d3e4ecbc2d0435c84f98f4/LICENSE) |

Impeccable 另有 [NOTICE](https://github.com/pbakaus/impeccable/blob/b5394650b94dbf5e6d03baa8765070bff6aa8d86/NOTICE.md)。Lucide 的许可证正文列有 Feather 派生图标声明。Penpot 的 [Enterprise](https://help.penpot.app/user-guide/account-teams/enterprise-plan/)、Magic UI 的 Pro 内容、Motion 的商业产品与外部服务按各自条款核查，不能从开源仓库推导全部功能免费。

需要复制第三方代码或资产时再针对实际文件、版本和用途保留所需声明；本轮方法参考不是未来任意复制的授权。来源和采用理由更新时保留旧修订，普通编码任务不自动更新这里的研究版本。
