---
name: skill-family-docs-check-site
description: 公开文档站的独立只读质量门禁与视觉体验验收技能。核验代码/CLI/退出码/Schema 事实零失真、站内链接与锚点可达、静态版面与 SVG 深色适配、解码后无私密路径或凭据泄漏、无过时限制词或虚构选项，并执行真机双主题×三视口视觉核收；全程只读，不修改正文或刷新覆盖锁。
---

# 只读检查与视觉体验验收

`skill-family-docs-check-site` 用于在正式发版前或文档改完后做独立只读体检。**全程不改动站点内容**：不修改 `site.dir/*.md`、`pages.json`、`site-coverage-lock.json` 或 `site.target`（仅在调用方明确传入 `--conclusion-output` 时新建一份结构化证明文件）。

## 一、适用场景与不做边界

- **什么时候用**：正式发版前验收、修改文档或渲染配置后的独立质量体检、核验 `-site` 仓库命名与公开 `README` 在线文档链接、检查死链/溢出/泄漏/过时限制词，或在任意目录核验已保存的检查证明文件时触发。
- **不做边界**：
  - 全程严格只读，绝不修改 `site.dir/*.md`、`pages.json`、`site-coverage-lock.json`、`site.target` 下的 HTML 或 `.git/index`。
  - 发现问题时只做精准定位与修复指引，绝不通过私自手改生成 HTML、重渲染或提前刷新覆盖锁来掩盖失败。
  - 若当前环境无法启动真实浏览器，绝不伪造或省略声明直接宣称已完成双主题视觉走查。

## 二、核心对象与输入输出契约

- **输入对象**：
  - 工作区配置与源文件：`public-release.json`、`pages.json`、`site.dir/*.md`、关联公开仓库 `README.md` 与 `package.json`。
  - 静态产物与证明输入：`site.target` 下生成的 HTML/CSS/JS/SVG 与 `site-baseline.json`，或通过 `--read-proof --proof-root <dir> --proof <rel>` 传入的历史证明文件。
  - 源码事实基线：目标工具 `--help` 实测输出、CLI 参数与退出码源码、`engines.node` 及 JSON Schema。
- **输出产物**：
  - 终端/会话验收报告（依次写明：`运行的命令与退出码`、`静态门禁各项结果`、`源码事实核对与双主题×三视口浏览器走查结果` 及 `具体修复建议`）。
  - 仅在调用方显式传入 `--conclusion-output /absolute/path/conclusion.json` 时排他新建一份结构化证明文件。

## 三、分步工序与脚本/子智能体分工

### 步骤 1：运行三条静态只读门禁命令（CLI 确定性检查）

在包含 `public-release.json` 的工作区根目录依次运行：

```bash
# 1. 检查源输入、-site 仓库命名、版本源同版一致、USER-GUIDE 覆盖闭环、公开 README 在线文档链接与派生目录防漂移、解码后防泄漏、覆盖快照、渲染基线及站内链接与锚点
npx skill-family-doc-render@0.8.1 --check-project --repo <name>

# 2. 纯 Node.js 静态 HTML/CSS 版面溢出抽检（默认 320,390,768,1280 四档像素宽度）、SVG 纯白底色与视觉认知负荷检查
# 默认仅输出视觉负荷提示不改变退出码；附加 --strict-visual-load 可把视觉负荷告警升级为退出码 1 硬阻断
npx skill-family-doc-render@0.8.1 --check-layout --repo <name>
npx skill-family-doc-render@0.8.1 --check-layout --repo <name> --strict-visual-load

# 3. 扫描技能指令与公开说明中的过时限制表述、失效相对路径引用及未实现的 CLI 选项
npx skill-family-doc-render@0.8.1 --check-stale-limits --repo <name>
```

若 `--check-project` 报告 README 派生目录标记区（`<!-- doc-render:toc:start -->` / `<!-- doc-render:toc:end -->`）与 `pages.json` 不一致，保持本技能只读边界，提示回到 `skill-family-docs-build-site` 运行 `npx skill-family-doc-render@0.8.1 --sync-readme-toc --repo <name>` 同步后再复检。

需要生成或读取结构化检查证明时，使用对应参数（读取证明不要求当前目录存在 `public-release.json`）：

```bash
npx skill-family-doc-render@0.8.1 --check-project --repo <name> --conclusion-output /absolute/path/conclusion.json
npx skill-family-doc-render@0.8.1 --read-proof --proof-root /absolute/proof-root --proof relative/conclusion.json
```

### 步骤 2：代码、命令行与 Schema 事实核对（主控只读核收）

静态命令返回退出码 `0`（其中 `--check-layout` 只是纯 Node.js 静态 HTML/CSS 分析）不能代替源码事实核对和真实浏览器视觉检查。在首次建站、整站改版、新增图表/组件或正式发版前，须逐项核对：

- **命令行参数与退出码真实存在**：实跑目标工具 `--help`，对照参数解析源码、`engines.node` 与退出码定义，逐处核对正文与表格里的命令示例、选项名、组合约束和退出码，确认没有虚构参数，也没有漏写必填前置选项（如 `--repo`）。
- **配置示例可直接通过校验**：确认文中的 `public-release.json`、`pages.json` 等 JSON/YAML 示例符合严格 Schema（例如 `versionSources` 键名满足 `^@[A-Z0-9_]+@$`），且排障小节列出的报错信息都能在源码中找到对应出处。
- **纯粹外部视角与自然中文表达**：确认正文无 `TODO` / `TBD` 占位符、无悬空替换提示、无本机绝对路径或测试凭据，不夹带新旧版本改造对比或内部审计免责套话，行文自然通顺、无自夸词和生硬翻译腔。
- **三文档 SSOT、README 七秒漏斗四件套与媒体分发边界**：确认公开知识站承载完整图文与脱敏截图，仓库 `README.md` 首屏严守七秒漏斗四件套（一句话尖锐楔子 + 1 张核心图 + 最短安装/预览入口 + `pagesUrl` 与自动派生目录，不堆砌长篇界面操作步骤，内部维护说明收至文末折叠或尾注），随包 `USER-GUIDE.md` 精简并纳入 `site.coverage.inputs`；同时核对脱敏截图 PNG 仅位于知识站 `site.dir/assets/`（像素层隐私脱敏由人工与核对清单复查，渲染器负责正文文本与引用路径防泄漏扫描），npm 工具包与插件包保持零截图 PNG。
- **信息架构新鲜度、工作台骨架、同版一致与深度核查**：确认 `docs/public/release.json` 与主包 `package.json#/version` 完全一致；若产品为图形工作台或本地控制台，核对 `pages.json` 是否正确配置 `productKind: "workbench"`、**首页受众是否唯一锁定「制作者与装机决策者」且未与「终端用户」平分首屏**；若随包附带 `USER-GUIDE.md`，确认已纳入 `site.coverage.inputs` 且其核心阶段/能力均已在公开站点充分展开，而非残留旧版界面页签名称或仅在页尾追加几行敷衍补丁；对低认知负荷排版，结合 `--check-layout --strict-visual-load` 核查全部 7 项静态规则：连续文字墙（`> 650` 字符）、宽表（`> 6` 列或 `> 18` 行数据）、缺语义 `alt` 配图、连续堆叠配图（`>= 3` 张）、单页截图数（`> 3` 帧）、局部特写尺寸（`> 1600x1000px`，关键词启发式）与全站总览图数量（`> 1` 张，关键词启发式）；对后两项未命中文件名或 `alt` 关键词的截图，须在人工视觉走查中一并复核。
- **独立公开文档仓 `-site` 命名与三处在线文档链接**：确认新建独立公开静态文档仓命名为 `<owner>/<id>-site`（`main:/` 部署，打 `site-v{version}` 标签；除声明 `legacySiteRepoAllowlist: true` 的历史存量仓外不使用 `-doc`、`-docs`、`-pages`、`-wiki` 后缀），且关联公开插件仓与 npm 包均已在 ① GitHub 仓库右侧 `About -> Website (homepageUrl)`、② `package.json#homepage`、③ 公开 `README.md`（含 `publicReadmePaths` 列出的全部公开包 `README`）首屏同步放上完整的 `https://` `pagesUrl` 链接，旧插件仓内重复的 Pages 已关停。

### 步骤 3：真机浏览器“浅色 + 深色双主题 × 390px / 1440px / 2560px”视觉走查（主控或浏览器子智能体）

通过只读静态服务（如 `python3 -m http.server -d docs/public/rendered 8080`，严禁使用会改写 `site.target` 文件的插桩预览工具）在真实浏览器中切换**浅色与深色两种主题**及 **`390px` 手机 / `1440px` 笔记本 / `2560px` 宽屏**三档视口，逐项检查：

1. **SVG 图表深色适配与宽窄屏版面**：在浅/深色切换及 `⌘K` 搜索遮罩下，站内 SVG 图表、`.diagram-body` 与放大弹窗均不出现刺眼纯白底块；`>=1920px` 宽屏下 `.doc-shell` 与顶栏对齐放宽至 `1560px` 且正文列保持 `780px` 行宽；`<=640px` 窄屏下宽流程图可在框内横向滑动或放大查看，整页不出现横向滚动条。
2. **提示框、提示词卡片与标题代码芯片**：`prompt` 提示词卡片左侧靛蓝紫竖条、浅靛蓝底色和顶部徽章清晰可辨，与终端代码块一眼分开；提示框标题、章节标题、卡片标题和图注里的行内代码均正常渲染为 `<code>` 芯片，无裸露反引号；深色模式下四色提示框边框对比协调。
3. **`Steps` 序号圆环对齐**：`.doc-step` 左侧数字圆环与右侧 `h3` 标题首行文字垂直居中对齐，竖向连接线不断裂、不错位。
4. **行内 `code`、`#` 标题锚点与表格断行**：正文短行内 `code` 不在连字符或空格处碎裂折行；桌面端悬停或键盘聚焦 `h2`–`h5` 时右侧 `#` 锚点平滑浮现（触屏端保持半透明可点），点击后能复制章节链接并弹出提示；表格首列参数名不被硬拆碎，超长路径在 `320px` / `390px` 窄屏下正常折行或框内滚动。
5. **复制提示条对比度与聚焦框样式**：点击复制代码或章节链接后，右下角提示条在浅色与深色主题下文字清晰（深色下不闪白底）；点击锚点跳转后标题不出现横跨整行的粗聚焦框，按 `Tab` 键切换交互控件时 `:focus-visible` 轮廓清楚可见。
6. **`⌘K` 搜索高亮与右侧目录滚动联动**：搜索结果用 `<mark>` 标出命中词，页面入口与小节入口摘要区分清楚；从页首一直滚到页尾底部时，右侧 `本页内容` 目录能逐节准确高亮到最后一节。
7. **`.doc-figure img` 原生灯箱与无障碍焦点复位**：点击任意正文配图（及使用键盘 `Tab` 聚焦后按 `Enter` 或 `Space`）均可复用 `#doc-diagram-dialog` 展开清晰大图（`object-fit: contain`，深色主题下图片边缘与弹窗底板对比清晰）；按 `Escape`、点击关闭按钮或遮罩收起弹窗后，页面滚动位置与键盘焦点精准复位回原触发图片；禁用 JavaScript 时，原图与 `<figcaption>` 仍静态可读且无失效按钮占位。
8. **底部分页与禁用脚本降级**：底部 `← 上一篇 / 下一篇 →` 翻页链完整；禁用浏览器 JavaScript 后，正文、折叠目录、平铺展开的宿主标签、静态图注和底部分页仍可正常浏览。

## 四、AI 首轮自审清单与完成判据

### 1. AI 首轮自审清单

- 是否全程保持只读，未修改任何 Markdown 源文件、`pages.json`、`site-coverage-lock.json` 或生成目录 HTML？
- 是否实际运行了 `--check-project`、`--check-layout` 与 `--check-stale-limits` 并如实记录退出码？
- 若当前环境无法打开真实浏览器，是否在报告中如实写明“未执行视觉走查”，绝未声称已完成？
- 发现失败时，是否精准指向应由 `skill-family-docs-build-site` 修改的源文件、行号或视口条件？

### 2. 问题定位、汇报格式与完成判据

- **失败阻断与定位规范**：静态命令返回退出码 `1` / `2` 或视觉走查发现问题时，原样列出失败阶段、文件与行号、视口/主题条件和退出码，说明应回到 `skill-family-docs-build-site` 修改哪份源文件或模板并重新渲染，绝不直接手改生成 HTML 或提前刷覆盖锁来掩盖问题。
- **固定汇报格式**：输出验收报告时依次写明：`运行的命令与退出码`、`静态门禁各项结果`、`源码事实核对与双主题×三视口浏览器走查结果（若当前环境无法打开真实浏览器，必须如实写明未执行视觉走查，不得声称已完成）` 以及 `具体修复建议`。
- **完成判据**：三条静态只读门禁均返回退出码 `0`，源码/CLI/Schema/外链事实核对无误，且双主题 × 三视口真机视觉核收通过（或已如实记录视觉走查未执行边界）。

<!-- @feature DOC1 @scenario S-01 S-02 -->
<!-- @feature DOC2 @scenario S-04 S-05 -->
<!-- @feature DOC3 @scenario S-06 S-07 -->
