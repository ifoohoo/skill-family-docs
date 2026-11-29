# 共享中文表达方法的安装、解析与覆盖规则

`skill-family-docs` 通过共享入口 `humanize-rewrite` 与 `agent-method-registry` 解析当前项目的中文写作实现。自 [ifoohoo/humanize-rewrite v0.1.2](https://github.com/ifoohoo/humanize-rewrite/tree/v0.1.2) 起，插件内置目录已**默认绑定 `shuorenhua`**（结合随包提供的个人中文行文偏好直接编辑原稿，保留完整上下文，不调用外部 Qwen 服务，也不做机械句长或连词统计）。

## 默认行为与项目覆盖（`agent-methods.yaml`）

1. **开箱即用默认项**：已安装 `humanize-rewrite@0.1.2`（或更新版本）时，无需在项目中额外编写配置文件，`resolve.mjs` 会直接返回已核验的 `shuorenhua` 技能入口。首次接入或排查环境时可调用 `humanize-rewrite-setup` 做只读检查。
2. **显式覆盖为项目本地实现或其他注册方法**：仅当项目希望改用本地定制技能或切换为 `chinese-humanize-rewrite` 时，才在项目根目录创建 `agent-methods.yaml`。例如指向项目内技能目录：

```yaml
schemaVersion: 1
overrides:
  humanize-rewrite:
    provider:
      scope: project
      skill: .agents/skills/shuorenhua
```

解析器严格尊重项目配置：`agent-methods.yaml` 指定合法实现时按覆盖执行；当目标方法被列入 `disabled` 或覆盖路径缺失、配置语法损坏时，解析器直接以非零退出码停止，绝不私自回退到其他实现。

## 环境隔离与宿主支持边界

- **本地只读解析与凭据保护**：Node.js 版本遵循项目与包的 `engines.node` 约束；`setup` 和 `resolve.mjs` 仅在本地只读检查目录、覆盖配置与 `SKILL.md` 真实路径，不发起任何模型请求，也不打印或记录密钥变量。
- **纯渲染与静态检查零模型调用**：执行纯渲染、`--check-project`、`--check-layout`、`--check-stale-limits`、`--status`、`--refresh-coverage` 或 `check:release-docs` 时，全程不调用任何表达模型。
- **多宿主统一身份解析**：`humanize-rewrite@0.1.2` 的 `resolve.mjs` 解析入口（底层绑定 `agent-method-registry`）原生支持 `codex`、`claude-code`（兼容 `claude`）、`antigravity`（兼容 `antigravity-ide`、`agy`）、`kimi`（兼容 `kimi-code`）、`workbuddy`、`codebuddy`、`qoder`、`grok`、`cursor` 与 `deepseek-harness`（兼容 `dsh`）共 10 个规范宿主标识与 5 个兼容别名，调用时按当前真实宿主标识传入 `--host`，不冒用其他宿主名称。
