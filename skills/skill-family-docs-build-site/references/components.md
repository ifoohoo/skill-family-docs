# 六类原生文档组件与现代 Markdown 写法参考

`skill-family-doc-render@0.7.1`（`format: "markdown-v2"` / `template: "modern"`，自动兼容已有 `markdown-v1` / `editorial` 配置）支持标准 GFM Markdown（多级嵌套列表、任务列表、表格对齐、删除线、普通引用块、水平分隔线、`{#custom-id}` 固定锚点），并提供以下 6 类面向 AI 技能族与命令行文档的原生组件。

## 1. 全站偏好记忆的多宿主切换标签组（`::: tabs`）

加上 `sync="host"` 后，读者在站内任意一页点选某个宿主（如 `Codex` 或 `Antigravity`），全站所有同组标签都会同步切过去并由浏览器记住偏好；访客关闭 JavaScript 时，各标签标题与内容会自动平铺展开，不影响阅读。

```markdown
::: tabs sync="host"
::: tab Claude Code
\`\`\`bash
/plugin install my-plugin@skill-family-hub
\`\`\`
:::
::: tab Codex
\`\`\`bash
codex plugin add my-plugin@skill-family-hub
\`\`\`
:::
::: tab Kimi
\`\`\`bash
/plugin install my-plugin@skill-family-hub
\`\`\`
:::
::: tab WorkBuddy
在应用内插件面板搜索并安装 `my-plugin`。
:::
::: tab Antigravity
克隆公开仓库至本地插件目录并重启窗口。
:::
:::
```

若某个位置只需要局部对比切换、不想联动全站其他页面，省略 `sync="host"` 直接写 `::: tabs` 即可。

## 2. AI 对话提示词卡片与静态高亮代码块

两类内容在页面上采用截然不同的视觉样式，方便读者一眼分辨：

- **`prompt` 对话提示词卡片**：使用 ```` ```prompt ```` 或 `::: prompt ... :::`，渲染为带左侧靛蓝紫竖条、浅靛蓝底色、顶部 `发给 AI 助手的对话提示词` 胶囊徽章的阅读卡片，长句自动折行。
- **终端与配置高亮代码块**：使用 ```` ```bash ````、```` ```sh ````、```` ```json ````、```` ```yaml ````、```` ```js ````、```` ```ts ````、```` ```markdown ```` 等语言标记，由内置零外部依赖着色器高亮语法并附上一键复制按钮。

## 3. 序号连线步骤流（`::: steps`）

把先后衔接的操作步骤写成 `###` 三级标题（可加 `{#id}` 固定锚点）或有序列表放入 `::: steps` 容器，页面会渲染出左侧数字圆环与竖向连接线：

```markdown
::: steps
### 第一步：声明站点配置 {#step-init}
在工作区根目录编写 `public-release.json`。

### 第二步：撰写页面并执行渲染 {#step-render}
运行 `npx skill-family-doc-render@0.7.1`。
:::
```

## 4. 导览卡片网格（`::: cards`）

适合放在首页或章节分流处，渲染为响应式卡片网格；支持 `title`、`href`（站内相对路径、锚点或外部 HTTPS 链接）、`icon`（`rocket`、`shield`、`sparkles`、`terminal`、`layers`、`book`、`wrench`、`zap`、`compass`、`check`）与可选 `badge`：

```markdown
::: cards
::: card title="快速上手" href="quickstart.html" icon="rocket" badge="3 分钟"
安装插件并发出第一条建站提示词。
:::
::: card title="防泄漏门禁" href="update-and-gates.html" icon="shield"
发版前自动拦截宿主机私有路径与凭据。
:::
:::
```

## 5. 目录结构树（`::: file-tree`）

用缩进列表配合 `# 说明` 描述目录骨架，自动生成文件夹/文件图标并将说明文字右对齐：

```markdown
::: file-tree
- docs/public/ # 公开站点根目录
  - site/
    - pages.json # 导航与页面清单
    - index.md # 产品总览正文
  - rendered/ # 静态生成产物（勿手动编辑）
    - index.html
:::
```

## 6. 四色语义提示框与图表内嵌（`::: tip/info/warning/danger` 与 `::: diagram`）

- **四色提示框**：支持容器写法（`::: tip`、`::: info`、`::: warning`、`::: danger`，后面可接自定义标题）以及 GFM 引用块写法（`> [!TIP]`、`> [!INFO]`、`> [!NOTE]`、`> [!WARNING]`、`> [!DANGER]`），内部可包含多段文字、列表和代码块。
- **安全图表内嵌（`::: diagram`）**：引用站内 `assets/` 目录下的安全 `.svg` 流程图或沙箱隔离的 Archify `.html` 交互图，自带弹窗放大查看与新窗口打开按钮：

```markdown
::: diagram src="assets/diagrams/workflow.svg" title="文档站编译与门禁检查流程" :::

::: diagram src="assets/diagrams/architecture.html" title="交互式系统架构图" height="460" :::
```

站点 Markdown 正文中严禁直接写原始 `<script>`、`<iframe>`、`on*` 事件属性或一级 `#` 标题（每页唯一的一级标题由 `pages.json` 的 `title` 生成）。
