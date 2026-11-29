# skill-family-docs

`skill-family-docs` 是面向 Claude Code、Codex、Kimi Code、WorkBuddy（含 CodeBuddy）与 Antigravity 的五宿主公开文档站插件，帮助开发者规划栏目、按外部读者视角撰写并增量维护文档站，再通过只读门禁完成上线前验收。

在线文档（GitHub Pages）：<https://ifoohoo.github.io/skill-family-doc-render-site/>

插件本身不内嵌渲染引擎，底层调用精确版本的 npm 包 `skill-family-doc-render@0.7.2`：以 `format: "markdown-v2"` 与 `template: "modern"` 编译现代三栏响应式页面、多宿主联动切换标签、AI 对话提示词卡片与静态语法高亮代码块、序号步骤流、导览卡片网格、目录结构树、`?v=<sha8>` 内容指纹、解码后防泄漏扫描及静态质量检查（已有配置中的 `markdown-v1` 与 `editorial` 自动平滑映射至新内核）。

## 五个技能入口

| 技能 | 适用场景与职责 |
| --- | --- |
| `skill-family-docs-help` | 介绍 5 个技能的分工边界、推荐入口及与渲染器 CLI 的配合方式 |
| `skill-family-docs-quickstart` | 按用户一句话任务描述选定对应技能，并在同一轮直接加载执行 |
| `skill-family-docs-setup` | 先做零写入环境与仓库诊断，展示完整的 `public-release.json` 与 `pages.json` 接入方案，经用户确认且复核无漂移后再写入配置 |
| `skill-family-docs-build-site` | 围绕外部使用者的实际操作顺序起草或增量更新页面，善用六类原生组件，通过 `agent-method-registry` 解析 `humanize-rewrite`（默认采用 `shuorenhua` 直接编辑自然中文）并通读核收，再渲染站点并按需刷新 `site-coverage-lock.json` |
| `skill-family-docs-check-site` | 独立只读质量体检：核对 CLI/Schema 事实一致性、站内链接与锚点、多视口零横向溢出、解码后无私有路径或凭据泄漏、无过时限制词及覆盖基线对齐 |

### 宿主加载路径与同步方式

Claude Code、WorkBuddy / CodeBuddy 与 Antigravity（通过根级 `plugin.json`）直接从插件根目录 `skills/` 加载；Codex 与 Kimi Code 从各自 `adapters/<host>/skills/` 加载。开发工作区中 `packages/skill-family-docs/skills` 是唯一手写源，四份 `adapters/*/skills/` 由 `npm run build:adapters` 自动生成，再由 `npm run check:adapters` 只读核对五套清单版本号、逻辑映射与逐字节内容一致。

## 日常配置与检查命令

新站点在 `public-release.json` 中声明如下：

```json
{
  "site": {
    "dir": "docs/public/site",
    "target": "docs/public/rendered",
    "pages": "pages.json",
    "format": "markdown-v2",
    "template": "modern",
    "publicSiteRepo": "your-org/my-plugin-site",
    "pagesUrl": "https://your-org.github.io/my-plugin-site/"
  }
}
```

`pages.json` 只需填写 `site: { title, tagline?, version? }`、可选 `groups: [{ id, title }]` 与 `pages: [{ id, title, navTitle?, summary?, group }]`。

在 `public-release.json` 所在目录运行渲染、覆盖快照管理与只读检查：

```bash
npx skill-family-doc-render@0.7.2 --repo <name>
npx skill-family-doc-render@0.7.2 --check-project --repo <name>
npx skill-family-doc-render@0.7.2 --check-project --repo <name> --conclusion-output /absolute/path/conclusion.json
npx skill-family-doc-render@0.7.2 --check-layout --repo <name>
npx skill-family-doc-render@0.7.2 --check-stale-limits --repo <name>
npx skill-family-doc-render@0.7.2 --status --repo <name>
npx skill-family-doc-render@0.7.2 --refresh-coverage --repo <name>
```

只读核验已保存的文档检查证明（不要求当前目录存在 `public-release.json`）：

```bash
npx skill-family-doc-render@0.7.2 --read-proof --proof-root /absolute/proof-root --proof relative/conclusion.json
```

## 中文表达方法衔接

`skill-family-docs-build-site` 通过共享入口 `humanize-rewrite` 与 `agent-method-registry` 解析项目选用的中文写作实现。自 `humanize-rewrite@0.1.2` 起，内置目录已默认绑定 `shuorenhua`（结合个人中文行文偏好直接编辑原稿，无需调用外部模型）；若项目在根目录 `agent-methods.yaml` 中显式配置了其他合法覆盖实现，则严格按项目配置执行，遇到禁用或无效路径时直接报错停止，绝不私自回退。纯渲染与全部只读检查均不调用任何模型。

## 安装、可用性与宿主支持范围

`package.json`、插件清单与平台清单中的版本号记录当前源码版本。目标版本完成发布、通过验证，并由 Skill Family Hub 接受登记后，方可从 Hub 安装（宿主是否生效以实际安装记录为准）。例如在 Codex 终端登记市场源并安装插件：

```bash
codex plugin marketplace add ifoohoo/skill-family-hub
codex plugin add skill-family-docs@skill-family-hub
```

Claude Code 与 Kimi Code 可在对话中依次执行 `/plugin marketplace add` 与 `/plugin install skill-family-docs@skill-family-hub`；WorkBuddy 在插件管理面板添加同一市场地址安装；Antigravity 将公开仓库克隆到本地插件目录后即可按根级 `plugin.json` 加载。

<a id="support-scope"></a>

| 宿主环境 | 加载路径与支持范围 |
| --- | --- |
| Claude Code | 通过 `.claude-plugin/plugin.json` 从 `skills/` 加载全部 5 个技能；完整支持诊断、起草渲染、只读检查与 `humanize-rewrite` Registry 解析 |
| Codex | 通过 `.codex-plugin/plugin.json` 从 `adapters/codex/skills/` 加载全部 5 个技能；完整支持诊断、起草渲染、只读检查与 `humanize-rewrite` Registry 解析 |
| Kimi Code | 通过 `.kimi-plugin/plugin.json` 从 `adapters/kimi/skills/` 加载全部 5 个技能；完整支持诊断、起草渲染、只读检查与 `humanize-rewrite` Registry 解析（安装或升级后执行 `/reload` 生效） |
| WorkBuddy / CodeBuddy | 通过 `.codebuddy-plugin/plugin.json` 从 `skills/` 加载全部 5 个技能；完整支持诊断、起草渲染、只读检查与 `humanize-rewrite` Registry 解析（安装或升级后需重启客户端刷新菜单） |
| Antigravity | 通过根级 `plugin.json`（10 键白名单）从 `skills/` 加载全部 5 个技能；完整支持诊断、起草渲染、只读检查与 `humanize-rewrite` Registry 解析 |

## 常见故障排查

- 安装后在技能列表中看不到插件时，先确认目标版本已正式发布并由 Skill Family Hub 接受登记，再检查宿主插件安装记录，必要时重启客户端刷新技能列表。
- `skill-family-docs-setup` 提示 Node.js 或渲染器缺失时，按 Node.js `>=22.22.2 <23` 要求和官方 npm 已发布的精确版本补齐依赖，不要把本地未发布候选当成线上可用版本。
- `--check-project` 报出覆盖落后、渲染漂移、站内坏链、版面溢出或过时限制词时，按终端指出的文件与阶段回到源 Markdown 或配置文件修复并重新渲染，不要手改生成的 HTML。

## 目录结构

```text
packages/skill-family-docs/
  package.json
  plugin.json                      # Antigravity 根级插件清单（读取 ./skills/）
  .claude-plugin/plugin.json
  .codex-plugin/plugin.json
  .kimi-plugin/plugin.json
  .codebuddy-plugin/plugin.json
  skills/                          # 5 个技能与参考文档的唯一手写源
    skill-family-docs-help/
    skill-family-docs-quickstart/
    skill-family-docs-setup/
    skill-family-docs-build-site/
    skill-family-docs-check-site/
  adapters/
    claude/                        # platform-manifest.json + 生成的 skills/
    codex/
    kimi/
    workbuddy/
  README.md
  CHANGELOG.md
  LICENSE
```

<!-- release-skill:capability:safe-first-command -->
> 安全起点：调用 `skill-family-docs-setup`。它先执行零写入只读诊断；发现可补齐缺项时先列出完整计划与文件改动范围，再询问是否执行。未获明确授权前不安装依赖、不改配置、不渲染，也不刷新覆盖快照。

<!-- release-skill:capability:external-write-boundary -->
> 外部写入边界：本插件不执行远端发布，也不自动修改宿主全局环境。用户明确同意 `setup` 展示且复核未漂移的计划后，只改动计划列出的本地项目配置文件；静态站点产物统一由渲染器写入 `public-release.json` 声明的 `site.target`。

Apache-2.0，详见 [LICENSE](LICENSE)。
