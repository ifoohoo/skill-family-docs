---
name: skill-family-docs-build-site
description: 公开文档站的核心信息架构设计、Markdown 创作、随产品变更增量刷新与纯渲染技能。面向外部使用者编写内容并调用六大原生组件，默认采用 shuorenhua 自然中文直接编辑；项目已声明 site 时，公开 API、CLI、配置或文档任务交付前也默认触发本技能评估知识站影响。
---

# 规划、创作、增量刷新与渲染文档站

`skill-family-docs-build-site` 负责把仓库里的真实代码、命令行参数和使用步骤整理成清楚好读、方便查阅的公开文档站。动手前先确认本次属于哪一种模式——**首次建站**、**增量刷新**、**纯渲染重建** 或 **显式结构/模板调整**——并守住对应模式的修改范围，不能把“只重新渲染”做成改写正文。

## 一、适用场景与不做边界

- **什么时候用**：
  - 项目已完成 `setup` 配置接线，需要首次规划栏目并编写整站内容；
  - 项目已声明 `site`，在公开 API、CLI、配置、制品或文档任务交付前需要评估并增量刷新受影响页面；
  - 仅需按现有 Markdown 重建静态 HTML（纯渲染重建），或在明确授权下增删页面、调整分组、迁移至 `markdown-v2` + `modern` 模板。
- **写作原则与不做边界**：
  - **100% 面向外部使用者写作，不把改版记录或审计材料写进教程**：把读者定位为“第一次下载使用这个工具或插件的外部开发者”，顺着“解决什么问题 → 怎么安装跑通 → 常见场景怎么用 → 命令行与配置速查 → 遇到报错怎么排查”展开；不把内部工程细节（版本锁内部字段、审计钩子、子智能体编排过程、制品图状态值）塞进公开文档；不夹带新旧版本对比日志（直接写明当前正确用法，不写“不再像旧版那样……”）；不夹带内部免责声明、取证台账或审批回执。
  - 若项目尚未在 `public-release.json` 声明 `site`，先转交 `skill-family-docs-setup` 完成零写入诊断与获批接入，不绕过前置配置直接强写。
  - 绝不直接手改生成目录 `site.target` 下的 `.html` 或 `site-baseline.json`；要求“只重新渲染”时绝不改动 `.md` 正文、`pages.json` 或 `site-coverage-lock.json`。

## 二、核心对象与输入输出契约

- **输入对象**：
  - 配置文件：`public-release.json`（含 `site.dir`、`site.target`、`site.pages`、`site.versionSources`、`site.coverage`、`publicSiteRepo`、`pagesUrl`、`publicReadmePaths`）与 `pages.json`。
  - 真实产品事实源：目标 CLI `--help` 实测输出、参数解析与退出码源码、`package.json` 的 `engines.node`、JSON Schema、Git diff 及（若启用）`artifact-graph` 变更上下文。
  - 随包写作规范：`references/components.md`（六大原生文档组件语法）与 `references/expression-registry.md`（共享中文表达方法解析与项目覆盖契约）。
- **独立公开文档仓 `-site` 命名、三文档单一事实源（SSOT）与三处在线文档链接契约**：
  - **三文档单一事实源分工与媒体分发边界**：公开知识站（`site.dir/*.md` 与 `pages.json`）是面向外部使用者的唯一完整图文事实源，承载场景教程、深浅双色图表与脱敏实机截图；仓库 `README.md` 严格定位为“七秒漏斗”，首屏聚焦四件套——**一句话尖锐楔子 + 1 张核心图 + 最短安装或预览入口 + 醒目 `pagesUrl` 链接与自动派生目录**（目录包裹在 `<!-- doc-render:toc:start -->` 与 `<!-- doc-render:toc:end -->` 之间，通过 `--sync-readme-toc` 按 `pages.json` 确定性同步，禁止人工抄写长篇操作步骤，内部维护说明收到文末折叠或尾注）；随包 `USER-GUIDE.md`（如有）保持精简离线速查并纳入 `site.coverage.inputs`。脱敏截图 PNG 仅存放于独立知识站 `site.dir/assets/`，像素画面脱敏靠人工与核对清单把关、渲染器负责正文文本与引用路径的写盘前防泄漏扫描；npm 工具包与插件包保持零截图 PNG。
  - 新建独立公开静态文档仓统一命名为 `<owner>/<id>-site`，使用 `main:/` 部署静态产物并打 `site-v{version}` 标签（不使用 `-doc`、`-docs`、`-pages`、`-wiki` 等后缀；仅历史存量仓可声明 `legacySiteRepoAllowlist: true` 豁免）；
  - 在 `public-release.json` 的 `repos[].site` 中填写 `publicSiteRepo`（如 `"<owner>/<id>-site"`）与 `pagesUrl`（如 `"https://<owner>.github.io/<id>-site/"`；多包工作区同时在 `publicReadmePaths` 中列出全部公开包的 `README.md` / `README.zh-CN.md`）；
  - 所有关联公开插件仓与 npm 包均须在三处同步放上完整的 `pagesUrl` 链接：① GitHub 仓库右侧 `About -> Website (homepageUrl)`、② `package.json#homepage`、③ 公开 `README.md` 首屏醒目位置，并关停旧插件仓内重复的 GitHub Pages。
- **输出产物**：写入 `site.dir` 的 `<id>.md`、`pages.json`（仅首次建站或显式调整时）及适配浅/深色模式的 `.svg` 图表；静态生成物写入 `site.target`（含 HTML、`assets/*`、`site-baseline.json` 与 `.nojekyll`）；以及按模式刷新的 `site-coverage-lock.json`。

## 三、分步工序与脚本/子智能体分工

### 核心写作与组件工序（内容创作与增量刷新通用）

1. **先核实源码契约**：动笔前实跑目标 CLI `--help`（或等效帮助命令），并直接阅读参数解析源码、退出码定义、`package.json` 的 `engines.node` 及全部相关 JSON Schema。不凭印象编造未实现的选项或退出码；文中的 JSON 配置示例必须通过对应 Schema 严格校验（不能为了避开 `@TOKEN@` 占位符检查而把示例键名改成不合 Schema 正则的小写；正文需展示占位符字面量时写 `\@TOKEN\@`）。
2. **顺着读者实际操作顺序组织页面与六类原生组件**：
   - **首页（`index.md`）**：直接讲清工具解决什么问题 + 1 张适配浅/深色模式的流程示意图（`::: diagram`）+ `::: steps` 三步上手主线 + `::: cards` 核心栏目导览卡片；
   - **快速上手（`quickstart.md`）**：明确环境版本要求 + `::: tabs sync="host"` 多宿主联动安装命令 + ```` ```prompt ```` 第一条发给 AI 的对话提示词 + `::: file-tree` 目录结构预览 + 本地静态服务器预览命令；
   - **场景指南页**：按产品的真实使用场景拆页，有几类场景就设几页，不凑固定页数；展示组件源码时紧接着放上真实渲染效果，让读者一眼对照；
   - **带 GUI / 桌面工作台产品的骨架与深度基线（`productKind: "workbench"`）**：区别于纯 CLI 或单一技能工具，若目标产品具备图形工作台、本地控制台或多阶段交互界面，应在 `pages.json` 的 `site` 中声明 `"productKind": "workbench"`（与既有 `"plugin"`、`"library"` 及省略字段完全兼容），让 `modern` 模板启用单受众紧凑首屏骨架（`data-product-kind="workbench"` 与首页 `is-workbench-home`，首屏紧凑边距同时覆盖首张 `.doc-figure` 与 `.diagram-frame`）。**工作台首屏受众唯一锚定「制作者与装机决策者」，明禁与「终端用户」平分首屏**，避免双角色入口分流撞车。首次建站或大版本升级时必须按真实界面主线拆分实操指南页（不把五六个核心阶段硬挤进一页几十行的简介），脱敏实机截图 PNG 仅放在知识站 `site.dir/assets/` 中供 `.doc-figure img` 展示，补齐基于真实报错码的排障页，并保持随包 `README.md` 与 `USER-GUIDE.md` 分工一致；
   - **低认知负荷视觉排版与 `.doc-figure img` 原生灯箱规范**：单段或连续纯正文段落累计不超过 `650` 字符即用小节标题、列表、步骤流、提示框或图示切分，避免无停顿文字墙；单张表格尽量控制在 `6` 列且 `18` 行数据以内；单页正文截图不超过 `3` 帧，相邻配图之间保留引导文字（不连续堆叠 `3` 张及以上配图），局部特写截图按目标交互区裁剪（建议 `<= 1600x1000px`），全站整屏总览图聚焦 `1` 张；每张 `.doc-figure img` 必须写明具体画面重点的中文 `alt`（勿留空或填文件名）。局部特写尺寸与全站总览图数量属于基于文件名与 `alt`/标题关键词的静态轻量启发式提示，未命中关键词的截图仍须靠人工核对。作者只需按标准 Markdown 语法插入站内图片（`![画面说明](<站点图片路径>)`），`modern` 模板即自动为 `.doc-figure img` 复用 `#doc-diagram-dialog` 启用原生灯箱（支持鼠标点击与键盘 `Enter` / `Space` 放大、`Escape` 或关闭后焦点与滚动位置精准复位，无 JS 时平稳降级为静态图注），无需手写额外灯箱脚本；
   - **双单元联合发版与同版约束**：若项目通过 `release-skill` 同步发布独立公开文档仓（`workspace-site` 单元），`docs/public/release.json` 必须与主包 `package.json#/version` 保持完全一致（在 `site.versionSources` 同时绑定两者且主包非私有包时，`--check-project` 会自动强制校验），且项目须在 `.release-skill/project.yaml` 中同时配置 `hooks.docs` 与 `workspace-site` 发布单元；
   - **参考与排障页（`cli-and-config.md` 等）**：集中列出完整 CLI 参数表、退出码含义、配置字段说明，以及真实可触发报错的恢复办法。
   - 参照 `references/components.md` 选用六类原生组件；站内 `.svg` 图表必须同时适配浅色与深色背景（使用透明/半透明底色，或在 SVG `<style>` 中编写 `@media (prefers-color-scheme: dark)` 与配色变量，不硬写刺眼的纯白底 `<rect>`）；页面 `title`、卡片 `title`、图表 `title` 等纯文本属性不放未解析的反引号；如果正文提醒读者“把尖括号里的占位内容换成……”，紧邻的 `prompt` 卡片里必须真的带有对应的 `<...>` 占位符。
3. **调用 `humanize-rewrite` 编辑自然中文并完成读者冷读**：阅读 `references/expression-registry.md`，通过 `agent-method-registry` 解析 `humanize-rewrite`——**默认采用 `shuorenhua` 结合个人中文行文偏好直接编辑原稿**（`humanize-rewrite@0.1.2` 及以上已默认绑定 `shuorenhua`），把处境、条件、动作与结果讲清楚，去掉自夸套话和生硬翻译腔；若项目在 `agent-methods.yaml` 中显式配置了其他合法实现则按项目配置执行，遇到方法禁用或路径缺失时立即停止并保留原稿。

### 四类操作模式执行步骤

#### 模式 1：首次建站
1. 若项目的 `public-release.json` 尚未声明 `site` 字段，先调用 `skill-family-docs-setup` 完成零写入诊断、方案确认与配置落盘。
2. 按产品的实际使用场景编写 `pages.json`（填写 `site: { title, tagline, version?, productKind? }`、可选 `groups` 与 `pages: [{ id, title, navTitle?, summary?, group }]`；图形工作台类产品设置 `productKind: "workbench"`）。
3. 核实 CLI `--help`、参数解析源码、退出码与 Schema 后撰写各页 `<id>.md` 及深浅双色自适应 SVG 图表，按 `shuorenhua` 完成自然中文编辑并站在首次使用者视角通读定稿，写入 `site.dir`；若公开 `README.md` 已放置 `<!-- doc-render:toc:start -->` / `<!-- doc-render:toc:end -->` 标记区，用 `--sync-readme-toc` 生成派生目录。
4. 依次同步 README 目录（如启用标记区）、刷新覆盖锁、渲染站点、运行三项只读检查（需要把视觉负荷提示升级为硬阻断时为 `--check-layout` 加上 `--strict-visual-load`），并在真实浏览器完成双主题视觉走查：

```bash
npx skill-family-doc-render@0.8.1 --sync-readme-toc --repo <name>
npx skill-family-doc-render@0.8.1 --refresh-coverage --repo <name>
npx skill-family-doc-render@0.8.1 --repo <name>
npx skill-family-doc-render@0.8.1 --check-project --repo <name>
npx skill-family-doc-render@0.8.1 --check-layout --repo <name> --strict-visual-load
npx skill-family-doc-render@0.8.1 --check-stale-limits --repo <name>
```

#### 模式 2：增量刷新（含公开 API/CLI 改动交付前的默认评估）
1. 查看 Git 已暂存、未暂存与未跟踪变更（启用 `artifact-graph` 的项目一并读取变更上下文），运行 `npx skill-family-doc-render@0.8.1 --status --repo <name>` 获取覆盖状态与变化文件列表。
2. **先执行结构重审触发检查（禁止提前刷新覆盖锁掩盖漏更）**：若命中以下任一条件——① 发生次版本或大版本能力跃迁（新增主界面范式、多个核心子模块或完整工作流阶段）；② 随包 `USER-GUIDE.md` 的一级目录结构已明显偏离 `pages.json` 导航结构；③ 源码与手册大改而文档站旧页面篇幅单薄或残留退役界面页签术语——**禁止按模式 2 仅在旧页面末尾追加几行补丁后直接跑 `--refresh-coverage`**，必须主动向维护者提议转入模式 4 重构导航与拆页。
3. 未触发结构重构时，再判断本次变更是否改变了外部用户可见的用法：
   - **改变了用户可见用法**：实跑更新后的 CLI `--help` 并核对源码与 `USER-GUIDE.md` 差异，同步更新受影响的 `<id>.md` 页面与 `README.md`（保留原有页面路径、分组顺序与 `{#id}` 固定锚点；若 `README.md` 含有目录标记区，运行 `--sync-readme-toc --repo <name>` 同步派生目录），完成自然中文编辑与外部读者冷读验收后写回 `site.dir`；**最后**才运行 `--refresh-coverage`、重新渲染并跑通全部只读门禁（改动了图表或组件时补做浏览器双主题走查）；
   - **纯内部调整且用户用法未变**：保持现有文档正文不动，记录核对依据，仅运行 `--refresh-coverage --repo <name>` 并确认 `--check-project` 通过。
4. 牢记：`--refresh-coverage` 只是对受控输入做字节哈希快照，**绝不等于语义覆盖证明**；任何场景下都不得在尚未完成正文实质更新与冷读核对前提前运行 `--refresh-coverage`。
5. 若用户明确要求“整篇重写”，仍在核实同一组源码事实的前提下重整行文，并保留既有页面 ID 与对外锚点。

#### 模式 3：纯渲染重建
当用户明确说明“只重新渲染”或“按现有 Markdown 重建静态页面”时，只运行确定性渲染与只读检查，**不改动任何 `.md` 源文件、`pages.json` 或 `site-coverage-lock.json`**。如果此时覆盖锁处于落后状态，照常完成静态页面重建，并在结果中如实说明“静态产物已按现有源重建，内容覆盖锁仍待审阅更新”。

#### 模式 4：显式结构调整或模板升级
仅在用户明确要求增删页面、调整导航分组、迁移到 `markdown-v2` + `modern` 模板或升级 `skill-family-doc-render` 版本时执行：先向用户列出新旧页面路径与锚点对照（尽量保留兼容锚点），再修改 `public-release.json` / `pages.json`、重新渲染，并完成全站链接核验与浏览器双主题走查。

## 四、AI 首轮自审清单与完成判据

### 1. AI 首轮自审清单

1. **只读静态门禁之外是否完成真机浏览器走查**：`--check-layout` 只在 Node.js 里静态分析 HTML/CSS 容器宽度与视觉负荷信号。**完成首次建站、整站改版或新增图表/组件后，必须在真实浏览器里跑完“浅色 + 深色双主题 × 390px 手机 / 1440px 笔记本 / 2560px 宽屏”视觉走查**，逐项确认深色图表对比度、`>=1920px` 宽屏 `1560px` 外框下正文保持 `780px` 行宽、`productKind: "workbench"` 单受众首屏聚焦、`.doc-figure img` 鼠标与 `Enter`/`Space` 灯箱展开及关闭后焦点与滚动位置复位、`prompt` 卡片左侧靛蓝紫竖条与顶栏徽章、`Steps` 序号圆环与标题首行对齐、行内 `code` 与悬停 `#` 锚点、`⌘K` 搜索命中 `<mark>` 高亮、右侧目录滚到底部时的跟手度以及底部分页链接。
2. **本地预览是否隔离**：启动只读 HTTP 服务访问 `site.target`（例如 `python3 -m http.server -d docs/public/rendered 8080`；不要使用会往正式 HTML 里注入随机标记的预览工具，确需使用时先复制到仓外临时目录再打开）。
3. **内容与外部视角是否干净**：是否无 `TODO`/悬空尖括号占位/标题反引号/新旧对比套话/内部审计术语，且所有 CLI 参数与配置示例均来自真实源码和 Schema？

### 2. 报错处理与完成判据

- **报错阻断与修复路径**：当 `--check-project`、`--check-layout` 或 `--check-stale-limits` 报错退出时，原样报告退出码和具体失败环节：正文漏更、出现未实现参数或占位符不对应时回到 `.md` 修正并刷新覆盖锁；HTML 基线漂移时重新执行渲染；配置违反 Schema 时修正 `public-release.json` / `pages.json`，绝不直接手改生成目录下的 `.html` 或 `site-baseline.json`。
- **完成判据**：对应模式的静态门禁（`--check-project`、`--check-layout`、`--check-stale-limits`）全部退出 `0`；涉及首次建站、改版或图表组件变更时已完成双主题 × 三视口真机视觉核收（若环境受限无法启动浏览器则如实说明未执行视觉走查）。

<!-- @feature DOC1 @scenario S-01 S-02 S-03 -->
<!-- @feature DOC3 @scenario S-06 S-07 -->
