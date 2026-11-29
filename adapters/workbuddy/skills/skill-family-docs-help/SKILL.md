---
name: skill-family-docs-help
description: skill-family-docs 技能族的能力导览。说明五个技能各自的职责边界、与 skill-family-doc-render CLI 的配合方式及最短上手路径，在不确定应选用哪个公开文档站技能时触发。
---

# skill-family-docs 能力导览

`skill-family-docs` 帮助开发者为技能族与命令行工具规划、撰写、渲染并核验现代静态文档站，无需自行搭建前端脚手架。它与独立 npm 命令行包 `skill-family-doc-render@0.7.1` 配合使用：技能负责完成本地接入、按外部使用者视角组织内容并把控可读性；命令行工具负责确定性 Markdown 编译、`modern` 三栏模板渲染、内容指纹防缓存（`?v=<sha8>`）、解码后防泄漏扫描与只读门禁检查。

## 五个技能如何分工

| 技能 | 什么时候用 | 核心动作与边界 |
| --- | --- | --- |
| `skill-family-docs-help` | 想先了解整体能力，或拿不准该调用哪个技能 | 梳理 5 个技能的边界、推荐入口和可直接复制的提示词，不写任何文件 |
| `skill-family-docs-quickstart` | 直接说出想完成的事，尚未点名具体技能 | 识别目标意图并在同一轮直接加载对应技能继续执行 |
| `skill-family-docs-setup` | 新项目首次接入文档站，或检查本地环境与配置是否就绪 | 先做零写入诊断并列出精确改动方案，经确认且复核未漂移后再写入本地配置 |
| `skill-family-docs-build-site` | 首次建站、随代码改动增量刷新页面、整篇改写或只重新渲染 | 按外部读者操作顺序组织栏目与六类原生组件，默认通过 `shuorenhua` 直接编辑自然中文并通读核收后执行渲染 |
| `skill-family-docs-check-site` | 发版前或改完文档后做全面只读验收 | 核对代码与命令行事实一致性、站内死链、多视口零横向溢出、防私有内容泄漏、过时限制词与覆盖基线 |

## 最短使用路径

1. **首次接入项目**：调用 `skill-family-docs-setup`。先做零写入环境探测与栏目规划，待维护者确认后再写入 `public-release.json`、`pages.json` 与文档门禁脚本。
2. **撰写新站或随功能迭代刷新**：调用 `skill-family-docs-build-site`。围绕外部开发者的实际使用任务起草或增量更新 Markdown 页面，完成自然中文编辑与首次读者通读后渲染生成静态站，并刷新 `site-coverage-lock.json`。
3. **只重建页面或做发版前体检**：只需按现有 Markdown 重新生成 HTML 时，直接告知 `build-site`“只重新渲染”；只做上线前只读检查时，调用 `skill-family-docs-check-site`。

## 与渲染器 CLI 的协作边界

- 配置文件唯一来源是工作区根目录的 `public-release.json`。新站点配置 `site.format: "markdown-v2"` 与 `site.template: "modern"`（已有配置中的 `markdown-v1` 与 `editorial` 会自动兼容映射至新内核）。独立公开静态文档仓统一命名为 `<owner>/<id>-site`（`main:/` 部署，打 `site-v{version}` 标签），在 `site` 下填写 `publicSiteRepo` 与 `pagesUrl`，并在关联公开仓库的 `About -> Website (homepageUrl)`、`package.json#homepage` 及公开 `README.md` 首屏三处同步写明在线文档地址，关停旧插件仓内重复的 Pages。
- `pages.json` 声明站点标题、标语、分组与页面顺序，各页正文存放在 `site.dir/<id>.md`。
- 常用只读检查命令（在 `public-release.json` 所在目录执行）：

```bash
npx skill-family-doc-render@0.7.1 --check-project --repo <name>
npx skill-family-doc-render@0.7.1 --check-layout --repo <name>
npx skill-family-doc-render@0.7.1 --check-stale-limits --repo <name>
npx skill-family-doc-render@0.7.1 --status --repo <name>
```

- 五宿主（Claude Code、Codex、Kimi Code、WorkBuddy / CodeBuddy、Antigravity）共用同一套 5 个技能；本插件不执行远端 Git 推送或软件发布。

## 回复导览要点

向使用者介绍时，直接结合当前诉求给出推荐调用的技能、推荐原因和一条可立即复制使用的提示词，不罗列与当前请求无关的空项。

<!-- @feature DOC1 @scenario S-01 -->
