# 变更日志

## 0.9.1 - 2026-12-13

- **锁步升版匹配 `skill-family-doc-render@0.9.1`**：同步主引擎的 Windows 路径分隔符归一修复与单仓根目录 `source: "."` 兼容修复，保持公开知识站、五宿主插件与 CLI 版本一致。

## 0.9.0 - 2026-12-12

- **工作台知识站三文档单一事实源（`DOC3` / `REQ-DOCS-002`）**：新增 `readme-toc-sync.mjs` 与工作台单受众首屏校验，统一 README、手册目录与在线知识站导航口径，自动拦截孤立入口与双头维护。
- **低认知负荷视觉灯箱与版面深度自检**：升级 `modern` 主题原生灯箱（`site.js` / `theme.css`）与 `layout-overflow.mjs` 视觉负荷静态检查，支持架构图与高密度配图无损缩放查阅，防止多视口溢出与遮挡。
- **独立专家评审门禁（`check-expert-review-gate.mjs`）**：接入多席位独立专家审阅收据核验脚本并同步更新 `skill-family-docs-build-site` / `skill-family-docs-check-site` 五宿主技能与适配器副本。

## 0.8.1 - 2026-12-06

- **同源 SVG 内联与手动深浅主题同步**：`::: diagram` 引用同源 `.svg` 时默认内联渲染，自动隔离局部 `id` 与 CSS 作用域，并将 `@media (prefers-color-scheme: dark)` 同步编译至 `html[data-theme="dark"]` 与系统默认回退规则，彻底消除手动切换浅/深色主题时架构图文字隐身的问题（放大预览弹窗同步克隆内联 SVG）。
- **正文机械合同新增未闭合加粗泄漏拦截**：`--check-project` 在正文、列表、表格单元格与标题中检测中文标点紧贴 `**` 导致的未解析加粗标记泄漏（自动放行 `code` / `pre` / `kbd` 内星号）。
- **现代文档主题细节精修**：修复深色模式下多宿主页签选中态层次反转与深色提示框正文高饱和绿字刺眼问题；为宽表格补充纯 CSS 横向滚动渐变提示与短列防孤字保护；微调 2560px 超宽屏侧栏观感、非交互面包屑色值及移动抽屉版本徽章。

## 0.8.0

- **`skill-family-docs-build-site` 新增结构重审触发门禁与 GUI 产品深度基线**：明确大版本/次版本能力跃迁、主界面范式变更或随包 `USER-GUIDE.md` 目录显著偏离 `pages.json` 时，禁止继续沿用模式 2 末尾补丁或提前刷新覆盖锁掩盖漏更，必须提议转入模式 4 重构导航与拆页；补充带图形工作台/交互界面产品的双色流程图、分阶段实操与排障页深度基线。
- **`skill-family-docs-check-site` 与 `skill-family-docs-setup` 对齐 `0.8.0` 机械门禁与双单元发版接线**：明确将 `hooks.docs` 与 `workspace-site` 发布单元同步接入 `.release-skill/project.yaml`，并在人工审校环节核查同版一致、随包 `USER-GUIDE.md` 覆盖与旧界面术语残留。
- 五宿主插件清单、四份平台适配器副本、`README.md`、`components.md` 及公开文档站同步升级至 `0.8.0`。

## 0.7.2

- 统一按四段式标准结构升级全部 5 个技能入口（`help`、`quickstart`、`setup`、`build-site`、`check-site`）的 `SKILL.md`：补全适用边界、核心输入输出契约、分步工序分工及 AI 首轮自审与完成判据，同时保持既有断言句式与无失效路径引用。
- 同步生成四份平台适配器副本（`adapters/{claude,codex,kimi,workbuddy}`），并将五宿主插件清单、四份平台清单、`components.md`、`README.md` 及公开文档站版本对齐至 `0.7.2`。

## 0.7.1

- 全面优化 5 个技能（`help`、`quickstart`、`setup`、`build-site`、`check-site`）、参考文档（`components.md`、`expression-registry.md`）与 `README.md` 的中文表达，清理生硬行文与新旧版本对比套话。
- 对齐 `humanize-rewrite@0.1.2` 的真实能力说明：明确内置目录默认绑定 `shuorenhua`，将开发工作区验证依赖升级至 `humanize-rewrite@0.1.2`，并同步更新 Claude Code、Codex、Kimi Code、WorkBuddy/CodeBuddy 与 Antigravity 五宿主对 `humanize-rewrite` 方法注册表解析的支持说明。
- 五宿主插件清单、四份平台清单、适配器副本及公开文档站同步升级至 `0.7.1`。

## 0.7.0

- 重塑技能体系为职责清晰的 5 个技能：`skill-family-docs-help`、`skill-family-docs-quickstart`、`skill-family-docs-setup`、`skill-family-docs-build-site` 与 `skill-family-docs-check-site`，清理旧的三技能碎片与机械句长/连词统计脚本 `check-style.mjs`。
- `skill-family-docs-build-site` 明确面向外部使用者写作，围绕真实任务组织弹性章节并善用 6 大原生文档组件，默认推荐通过 `agent-method-registry` 采用 `shuorenhua` 自然中文直编与外部读者冷读核收。
- `skill-family-docs-setup` 引导配置简洁的 `markdown-v2` + `modern` 站点与弹性 `pages.json`。
- 五宿主（Claude Code、Codex、Kimi Code、WorkBuddy/CodeBuddy、Antigravity）插件清单、平台清单与四份适配器副本同步升级至 0.7.0。

## 0.6.8

- 独立编辑子智能体通过 Registry 按 `humanize-rewrite` 解析外置通用中文编辑方法，默认使用 `chinese-humanize-rewrite`。遵循项目覆盖和禁用配置，解析失败时不绕过配置。
- `setup` 引导安装默认方法或用户指定的替代方法。
- 删除原内嵌通用写作流程和模型调用脚本，站点页面结构与领域检查仍由 Docs 负责。

## 0.6.7 - 2026-10-19

### 变更

- 包、四份插件清单、四份平台清单及 README 当前坐标与渲染器、公开站点对齐为本地候选 0.6.7。
- 随本版纳入已验收的公共写作参考：`references/shared-writing-workflow.md` 与 `references/expression-service-config.md`。`style-guard` 读取这两份参考执行知识站领域边界；`setup` 只读取配置参考，缺项时展示其中完整三示例，不阻断纯渲染。
- 公开插件参考页说明上述两份参考的存放位置、职责划分，以及二者仍处于本地候选状态，未随正式发布对外提供。
- `test/check-adapters-sync.test.mjs` 将公共成员数由 11 调整为 13，并新增引用检查与独立消费检查；该测试为已验收增量，本批次不作变更。
- 先存 `skill-family-docs-render-site` 源与四份宿主投影已独立核对，获准纳入后续本地提交，归属不变。其中命令示例指向已发布的 `skill-family-doc-render@0.6.6`。
- 六个技能入口、表达主流程、依赖关系与校验逻辑维持不变。

### 说明

- 0.6.7 当前为本地候选版本，未正式发布。本条记录基于源码变更；正式发布、Hub 登记及宿主加载以相应实际记录为准。Artifact 及其他族不得将本地路径视为已发布合同。

## 0.6.6 - 2026-10-18

- 包、四份插件清单、四份平台清单及 README 当前坐标与渲染器、公开站点对齐为本地候选 0.6.6。
- 公开刷新页澄清本地恢复、真实预览入口与限定纯渲染完成口径；配套索引修复由 `skill-family-doc-render` 实现，插件不复制机制。
- README 集中记录 0.6.5 已知组合及限制，当前所有宿主 0.6.6 原生交付尚未验证。
- `help` 文档新增对 README 支持说明的链接，六项技能入口身份与表达主流程保持不变。
- 设计补充能力验收标准引用，区分直接能力验证与已有方法补充，不修改原始需求标准。
- 更新源码维护流程：`packages/skill-family-docs/skills` 为唯一编辑源；开发工作区根目录执行 `npm run build:adapters` 显式生成四 adapter skills 副本（含配套脚本与参考资料），替代人工同步；`npm run check:adapters` 仅执行只读校验，发现差异不自愈。
- 本条记录源码变更；正式发布、Hub 登记和宿主加载各以对应的实际记录为准。

## 0.6.5 - 2026-10-17

### 修复

- 修正 `skill-family-docs-style-guard` 根技能及 Claude、Codex、Kimi、WorkBuddy 四份手写 adapter 中陈旧的候选状态句，明确 0.6.0 已分发可配置脚本，主流程替换已随 0.6.1 正式发布并分发。纯渲染、机械检查和发布检查不外发材料，宿主实际加载状态仍需分别核验。

### 变更

- 包、四份插件清单、四份平台清单与渲染器、公开站点对齐为 0.6.5。`skill-family-docs-help`、六个技能入口和表达主流程保持不变。

### 说明

- 本条记录源码变更；正式发布、Hub 登记和宿主加载各以对应的实际记录为准。本次状态句修复不代表全部审计缺证已经消除，原始失败记录保留。

## 0.6.4 - 2026-10-14

### 修复

- 将 Codex、Kimi 插件清单中的 `interface.developerName` 从 `ifoohoo` 更新为 `广州市风荷科技有限公司`，与 `package.json.author.name` 字段完全一致。真实仓库 URL 和历史版权信息保持不变。

### 变更

- 包、四份插件清单、四份平台清单与渲染器、公开站点统一为 0.6.4。技能入口、表达链结构与渲染行为均未发生变化。

### 说明

- 0.6.4 当前为本地候选版本，尚未正式发布。正式发布、Hub 登记及宿主更新仍需后续流程核实。除联合版本对齐外，本次产品修复仅涉及插件清单中 `interface.developerName` 字段的对齐，不涉及任何渲染器行为、API、CLI 参数、模板或依赖的调整。

## 0.6.3 - 2026-10-14

### 变更

- 作者与描述对齐包真源。`package.json` 补上作者广州市风荷科技有限公司；Claude、Codex、Kimi、CodeBuddy 四份插件清单的作者与描述改为与该包一致。该修复和当时的覆盖锁刷新已在版本对齐前进入当前 HEAD（`bd0b6dc`）。四份平台清单没有作者或描述字段，本版只把它们的版本号与包版本对齐。
- 宿主更新接线已在版本对齐前进入当前 HEAD（`cb64890`）。发布配置中的 `skill-family-docs` 单元补上 `localHostUpdate`，声明 claude、codex、kimi、codebuddy、workbuddy。本版不改变六个技能的入口、拟稿流程或渲染行为。
- 包、四份插件清单、四份平台清单与渲染器、公开站点统一为 0.6.3。文档插件 README 的本地候选版本号改为 0.6.3。已验证安装示例仍使用 0.6.0，不把本版的 Hub 登记或宿主更新写成已经完成。

### 说明

- 本地源版本为 0.6.3 候选，不代表已经正式发布。已发布的 0.6.2 保留，不覆盖该版本。本版的发布、Hub 登记与各宿主实际加载仍分别核实。覆盖锁沿用 `bd0b6dc` 的刷新结果，本窗不重复执行 `--refresh-coverage`。

## 0.6.2 - 2026-10-13

### 变更

- 修正过期能力状态句。`skill-family-docs-help` 的源文件与 Claude、Codex、Kimi、WorkBuddy 四份 adapter，以及 `packages/skill-family-docs/README.md`、仓库根 `README.md`，现写明「主流程替换已随 0.6.1 正式发布并分发。」help 与插件 README 原先把它写成尚未发布的本地候选；根 README 原先写的是仍需新版本发布和各宿主更新验证。
- 上述正文修正已在版本对齐前进入当前 HEAD。这些文件属于覆盖输入，`site-coverage-lock.json` 已由原 `--refresh-coverage` 入口按当时内容刷新。本版不改变六个技能的入口、拟稿流程或渲染行为。
- 包、四份插件清单、四份平台清单与渲染器、公开站点统一为 0.6.2。文档插件 README 的本地候选版本号改为 0.6.2。已验证安装示例仍使用 0.6.0，不把 0.6.1 的 Hub 登记或宿主更新写成已经完成。

### 说明

- 本地源版本为 0.6.2 候选，不代表已经正式发布。0.6.1 已发布只说明该版主流程替换已经分发；本版的发布、Hub 登记与各宿主实际加载仍分别核实。

## 0.6.1 - 2026-10-12

### 变更

- 首次起草、内容刷新和显式整篇重写改由 `style-guard` 的可配置脚本拟稿主流程完成。宿主先整理事实、读者任务和审核大纲，再按完整语义单元顺序拟稿，把已接受前文传给后续单元；候选核收后才写入正文。
- 缺配置、服务调用失败或候选未接受时，保留原稿并报告表达优化未完成，不回退旧宿主表达流程冒充完成。纯渲染、机械检查和发布钩子不调用表达模型。
- 修复从技能目录符号链接调用 `expression-outbound.mjs` 时静默退出 0、没有执行拟稿的问题。脚本通过真实路径确认 CLI 入口；作为模块导入时仍不执行拟稿。
- setup 引导用户在自己的 shell 中配置 OpenAI 兼容服务的 base URL、模型及 API key 的环境变量来源，并只在本地检查变量存在、非空与凭据变量名合法性，不联网或显示变量值。说明重新加载 shell 和重启宿主的生效边界；表达配置缺项不阻断纯渲染、机械、治理或发布检查。
- 包、四份插件清单、四份平台清单与渲染器、公开站点统一为 0.6.1。

### 说明

- 模型产出候选和机械检查通过不能代替语义核收、真实视觉验收或独立审阅。发布、Hub 登记与各宿主实际加载仍分别核实。

## 0.6.0 - 2026-10-11

### 新增

- `skill-family-docs-style-guard` 增加随插件分发的可选外发表达脚本 `expression-outbound.mjs`。消费者自行配置 OpenAI 兼容 endpoint、model，以及存放凭据的环境变量名。脚本把候选写到调用方指定的仓外路径，并输出 `candidate-produced` / `not-configured` / `failed` 状态。失败即停。脚本没有接受权。
- 首次生成、内容刷新和显式整篇重写在 style-guard 表达检查中可以调用该脚本。纯渲染、项目检查、读证、覆盖刷新、发布钩子和 `check-style.mjs` 不调用。

### 变更

- 包清单、四份插件清单与四份平台清单统一更新为 0.6.0。
- 与渲染器和公开站点的 0.6.0 联合发布对齐版本。

### 说明

- 本源版本提供该脚本，不等于已发布能力，也不构成表达质量保证。安装和 Hub 登记以正式发布记录为准。

## 0.5.0 - 2026-09-28

### 变更

- `skill-family-docs-help` 与 `skill-family-docs-render-site` 按精确版本 `skill-family-doc-render@0.5.0` 说明出证和读证。执行前先确认官方 npm 已提供该版本。已发布的 0.4.5 没有 `--conclusion-output` 和 `--read-proof`。
- 包清单、四份插件清单与四份平台清单统一更新为 0.5.0。
- 公开命令参考改为同一 `0.5.0` 用法。页面 ID、标题、锚点和历史五类宿主的入口范围保持原记录。

### 说明

- 出证和读证使用本地候选上已经完成的机械验证。该记录的场景、退出码和覆盖限制保持原样。0.5.0 的发布、Hub 登记和四个宿主的新回复验收，以各自的官方记录为准。
- 旧证明只记录原目标当时的结论。机械检查通过只说明机械范围。记载未通过、未完成或未能开展检查的证明，结论保持为未通过。

## 0.4.5 - 2026-09-10

### 修复

- 收紧 setup 既有接入事务：先展示完整、可复核的安装计划，再请求用户授权。计划绑定精确版本、来源、命令、环境变量、配置值、写入路径与成功信号；授权前不写项目、缓存、日志或宿主持久状态。
- 执行前重新核对整份计划。配置值尚未确定或项目事实已变化时，setup 不执行任何计划前缀，而是重新出具计划。
- 已有自定义站点按保留现状、兼容接入、冲突和显式迁移分流。配置完整但正文尚未生成时，状态明确报告为“接入配置完成，等待首次生成”。

### 变更

- 四类插件清单与平台清单统一更新为 0.4.5。

## 0.4.4 - 2026-09-10

### 改进

- setup 改为连续的“检查、精确计划、影响说明、授权、执行、复验”事务。裸调用发现缺项时会说明官方版本来源、完整安装命令和文件影响，再询问是否执行；授权前不写项目或旁路状态，Git 查询也禁用 optional locks，避免刷新索引。已有自定义站点按保留现状、兼容接入、有冲突和显式迁移分流。
- setup 会展开并核对覆盖模式，保留合法但尚未跟踪的产品输入，并排除缓存、日志、安装依赖和生成物等不稳定内容。
- render-site 与 style-guard 改用同一条实际使用场景说明适用条件、必要输入、操作入口、成功结果和失败恢复。架构说明只在读者需要选择入口或定位故障时展开。
- 收敛 Claude Code 的技能发现路径，继续保持根技能与 Claude、Codex、Kimi、WorkBuddy 四份 adapter 的成员和字节一致。
- 四类插件清单与平台清单统一更新为 0.4.4。

## 0.4.3 - 2026-09-09

### 修复

- 为 WorkBuddy 与 CodeBuddy 增加插件根目录 `skills/` 投影，并让 CodeBuddy 插件清单直接指向该目录。WorkBuddy 桌面端的斜杠菜单不读取自定义 adapter 路径；此次修复让六个已加载技能也能作为斜杠入口显示。
- `check:adapters` 现在逐文件核对根目录投影与 WorkBuddy adapter 的成员和字节，防止兼容投影演变为第二事实源。

## 0.4.2 - 2026-09-09

### 修复

- `skill-family-docs-quickstart` 选择目标技能后会在同一轮调用它，不再只返回技能名。业务判断和完成标准仍由目标技能负责。
- `skill-family-docs-render-site` 禁止把正式输出传给可能写回文件的预览工具。需要这类工具时先复制到仓库外的临时目录，预览后再把只读项目检查作为最后一步。
- `skill-family-docs-style-guard` 接受 `NOTE`、`TIP` 和 `WARNING` 三种 Markdown 提示块标记，仍会拦截提示块正文中的感叹号。
- `skill-family-docs-setup` 优先复用项目已经精确安装的命令行工具，并用完整结构化读取或完整文件搜索证明接线缺失，避免截断读取造成误判。

### 变更

- 工作区使用的 `artifact-graph` 升级到 0.12.0，`release-skill` 升级到 0.9.16。渲染器及其 Foundation 0.18.0 依赖不变。
- 包清单、四份插件清单与四份平台清单统一更新为 0.4.2。

## 0.4.1 - 2026-09-07

### 新增

- 新增 Claude Code 与 Codex 插件清单及 adapter。两个新 adapter 与 Kimi、WorkBuddy 继续共享同一组六技能，style-guard 的脚本和参考资料也保持逐字节一致。
- `check:adapters` 通过 Foundation 0.18.0 的 `describeHost` 和 `verifyHostPeers` 核验 Claude Code、Codex、Kimi Code、WorkBuddy 四个宿主及其权威路径分类。

### 变更

- 包清单、四份插件清单与四份平台清单统一更新为 0.4.1。README 增加四宿主经 Skill Family Hub 安装本版本的入口。

## 0.4.0 - 2026-09-07

### 变更

- 六个技能转向 `markdown-v1` 和包内 `editorial` 模板。新站由 `pages.json` 管理分组目录、页面职责和教程顺序，项目不再编写主题 CSS 或页面 JavaScript。
- `skill-family-docs-setup` 保留默认只读诊断；只有用户明确要求接入或准备并接线时，才补齐当前项目的本地配置，并保留既有文档检查。
- `skill-family-docs-render-site` 分开首次生成、内容刷新、纯渲染和显式结构或模板升级。普通刷新保留目录与模板，纯渲染不更新正文或覆盖快照。
- 发布前恢复提示统一指向 `skill-family-doc-render --check-project --repo <name>` 的实际输出。发布钩子只读阻断，不调用 LLM 改正文。
- `check:adapters` 新增版本一致性检查。包版本、Kimi 与 CodeBuddy 插件清单、Kimi 与 WorkBuddy 平台清单必须一致。

## 0.2.1 - 2026-09-07

### 变更

- `skill-family-docs-render-site` 把知识站影响判断纳入日常任务收尾。未建站项目先经 setup 只读诊断再创建，已有站点按 Git 变化、artifact-graph 上下文、覆盖状态、语义判断、风格审校、覆盖刷新、渲染和最终检查的顺序增量更新。新工作流说明 `site.versionSources`、`site.coverage`、覆盖快照和 status/refresh 退出码合同。
- `skill-family-docs-style-guard` 的确定性检测器支持直接读取 HTML。它从 `<main>` 抽取正文，排除导航、页脚、样式、脚本和代码区，并把命中定位到原 HTML 行号。Markdown 行为与既有规则保持不变。
- 渲染器 0.3.0 发布后统一使用该精确版本。安装和 npx 示例不再引导用户获取缺少新合同的旧版本。

## 0.2.0 - 2026-09-05

发布坐标：tag `skill-family-docs-v0.2.0`。

### 不兼容变更

四个技能从 0.1.1 的裸名改为携带插件前缀的名称：

- `help` → `skill-family-docs-help`
- `render-site` → `skill-family-docs-render-site`
- `style-guard` → `skill-family-docs-style-guard`
- `site-design` → `skill-family-docs-site-design`

0.2.0 不保留旧名称的兼容别名。已有调用、说明或自动化需要改用右侧的新名称。

### 新增

- 新增两个标准公共入口，kimi 与 workbuddy 两平台同名文件逐字节一致：
  - `skill-family-docs-setup`：只读环境就绪检查（安装闭包、Node 与 CLI 可用性、
    `public-release.json`、站点源、渲染前置条件）。不安装、不写配置、不渲染、不发布。
  - `skill-family-docs-quickstart`：意图路由，指向 help / setup / render-site /
    style-guard / site-design。只路由，不承载执行生命周期。

### 变更

- 移除插件仓自带的 `.claude-plugin/marketplace.json`。Kimi Code、CodeBuddy 与
  WorkBuddy 统一通过 `ifoohoo/skill-family-hub` 发现插件；插件仓只保留平台清单和
  插件载荷。

- 六个入口按冻结架构收敛为三个标准入口（`help`、`setup`、`quickstart`）和三个业务入口
  （`render-site`、`style-guard`、`site-design`）。Kimi 与 WorkBuddy 保留两份真实 adapter
  目录；共享载荷不替代 CodeBuddy 的独立宿主验收，也不增加第三份 adapter。
- Foundation 三包精确采用 0.18.0；渲染器与插件协同使用 Node.js `>=22.22.2 <23`。
- Audit 814 尚未完成全量审计，局部审阅结果不构成正式全量认证。

## 0.1.1 - 2026-08-12

### 变更

- 分发切换为 bundled-family：插件仓自带 `.claude-plugin/marketplace.json`，codebuddy 市场消费改为经该市场文件 rerouting（提交 `51b708f`、`90ed2c1`）。

## 0.1.0 - 2026-08-12

### 新增

- 初始版本：kimi + workbuddy 双平台插件，help / render-site / style-guard / site-design 四技能，style-guard 附纯 Node 检测器 `scripts/check-style.mjs`。
