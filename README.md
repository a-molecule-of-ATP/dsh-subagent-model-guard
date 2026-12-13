# 子智能体模型路由守卫（dsh-subagent-model-guard）

> ## ⚠️ 已停止维护（2026-12-13）
>
> 最后发布版本：**v0.2.2**。此后本仓库只做勘误，不再接受功能变更。
>
> **为什么停**：DSH 0.2.3 起，子智能体的模型选择改为每次调用读取 Host 设置（提交 `7622766`），
> 本插件的两个替身工具失去了主要存在理由。
>
> **为什么不能再这样用**：替身工具注册在 **Agent 自己的上下文**里，不随插件销毁。插件重载后，
> Agent 里留下的是旧版本的闭包，新版本又注册了一份。在 DSH 0.3.x 上，旧闭包仍按 0.2.x 的
> `current()` 读取名单，而 0.3.0 已移除该方法，于是它判定「没有名单」、`active()` 恒为 `false`，
> **四个入口全部静默放行**——与此同时 `guard_selfcheck` 仍显示 `active=true`。
>
> 实测（DSH `0.3.0-rc.1`）：`guard_selfcheck` 报告 `workbuddy/hy4flash` 会被拒绝，
> 实际派发却成功启动。
>
> **替代路径**
>
> - **DSH 0.3.x**：改用 [dsh-inherit-guard](https://github.com/a-molecule-of-ATP/dsh-inherit-guard)。
>   它只保留 `agent/created` 一个钩子，只校验「省略模型时实际会跑的那条路由」，不向任何外部上下文注册工具。
> - **DSH < 0.3.x，且确实需要替身工具绕开会话快照**：固定 **v0.2.2** 仍然可用。
> - **继续用本版本上 0.3.x**：不建议。上面那个静默放行会一直存在，且不会有提示。

一个为 DeepSeek Harness 的「派发子智能体」把门的 DSH 插件：按 provider/model 白名单拦截子智能体路由，堵住「省略模型就静默回退父级模型」这条绕过口子，并可选替换官方 `subagent` 工具让新上架模型立即可用。**它不新增业务工具，只守卫与替换已有的派发能力，另提供一个只读诊断工具。**

## 为什么做这个

DSH 的子智能体派发有两处与「实际运行的是哪个模型」有关的问题。

一是**继承**。派发时省略 `model`，子智能体会继承父级路由。这本身是合理的设计，但当成本或权限取决于模型时，实际执行的模型就应当是可校验的，而不该只取决于调用方是否显式写了 `model`。

二是**会话快照**（会话启动时记下的模型选择策略）。官方白名单在会话启动时冻结，此后新上架的模型在既有会话中派发不出去。

插件对前者做校验——包含继承路径，实际会运行的 provider/model 都要过白名单；对后者提供可选的替身工具，绕开会话快照。名单仍以官方设置为准，插件不维护自己的一份。

> **术语说明（请先读）**
> - **参数**：智能体每次派发子智能体时传入的值，只对本次派发生效，例如 `provider`、`model`、`cwd`。
> - **设置**：你在插件页配置、跨派发持续生效的值，例如 `strict`、`enforcement`、`replaceSubagentTool`。

## 它提供什么

它对 DSH 已有的派发链路做五件事：

- **路由校验（Gate）**：在 `agent/created` 和/或包住 `ctx.subagents`（由 `enforcement` 决定 `agent-created` / `start-activation` / `both`）校验子智能体真正要跑的 provider/model。两条路径都覆盖——既管官方 `subagent` 工具，也管 workflow 里绕过工具层的 `agent()`。守卫对象包括官方 `subagent` 与 `subagent_fork` 两个派发工具（`tools/pre-execute` 层负责给出可读的拒绝原因）。
- **可选替换官方 `list_subagent_models` 工具**（`replaceListModelsTool:true`）：官方那份按会话快照回答，会话期间新加的模型会被报成不可用，而且报错是 `not allowed for this Session`——看起来像权限问题，其实是会话快照过期。本插件那份改按**当前官方设置**回答，与守卫的放行依据同源，输出格式与官方对齐（provider 列表、模型列表、推理档位三段）。建议与 `replaceSubagentTool` 一起开，否则列出来的模型可能派不出去。
- **可选替换官方 `subagent` 工具**（`replaceSubagentTool:true`）：用本插件自己的 `subagent` 替身工具取代官方全局工具，直接走 `ctx.subagents.startActivation()`，绕开会话快照，让新发布的模型在旧会话里也能立刻使用；`subagent_fork` 刻意不替换（它的 `fork` provider 行为不同，半吊子的替身只会更糟）。替身工具的 `cwd` 参数**始终可用**（它早已不再是设置项），用于指定子智能体的初始工作目录。
- **审计与拒绝记录**：可选的每步审计（`auditEveryStep`，只记不拦）与内存中的最近拒绝记录（`recentDenialLimit`，绝不落盘，因为包含模型名）；审计可按 `auditDedupeMs` 去重。
- **只读自检工具 `guard_selfcheck`**：严格只读、不改任何状态。它报告本插件实例的当前生效状态（严格/启用标志、enforcement 模式、官方白名单的读取结果、闸门与替换工具安装情况、最近拒绝计数），供排查「某个路由为何被放行或拒绝」。唯一的参数是可选的 `route`（`"provider/model"`）——传了它就在**不派发**的情况下回答「这条路由现在会不会被放行、为什么」。它是诊断工具，不是业务工具。

**放行依据只有 DSH 官方的子智能体白名单**：每次派发实时读取 `subagentModelSelection` 服务——0.3.x 用 `allowedRoutes()`（返回 `undefined` 表示官方已关闭），0.2.x 回退到 `current()`；两种形状的「关闭」语义不同，插件分别处理，不会把「关闭」误当成「空名单」。官方列表为空、官方关闭、或服务不可用时不拦截（与 DSH 原生行为一致）。本插件不维护自己的白名单、黑名单，也不支持通配符——要封禁某个模型，请到官方设置里把它删掉。

它带**设置页**（8 项）：总开关 `strict`、错误信息是否暴露名单、审计与去重、执行点（三选一）、是否用替身工具。名单不在这里配——去 DSH 官方设置里改。

## 安装（本地 bundle）

本插件以 `link:` 方式装进你的 profile（vendored 依赖必须随目录链接，见下方「已知限制」）。插件包自带的 `cordis.patch.yml` 内容为：

```yaml
- insert:
    - id: subagent-model-guard
      name: '@local/dsh-subagent-model-guard'
```

在 profile 的 `cordis.patch.yml` 里插入同样一条，即可把 `@local/dsh-subagent-model-guard` 这一行挂到 Loader：

```yaml
- insert:
    - id: subagent-model-guard
      name: '@local/dsh-subagent-model-guard'
```

`id` 是 Loader 行 id，`name` 必须与 `package.json` 的 `name` 一致。装好后到 DSH 官方设置里配好白名单，再到插件页选执行点；若要用新上架模型，打开 `replaceSubagentTool`。

## 设置项

与 `index.js` 中的 `Config`（Schemastery schema）逐项对应，共 **8 项**；全部为 `.volatile()`，保存后立即生效，无需重启插件：

| 字段 | 类型 | 缺省值 | 说明 |
|---|---|---|---|
| `strict` | boolean | `true` | 关闭后整段守卫失效，所有路由一律放行。 |
| `includeAllowedListInError` | boolean | `true` | 拒绝时是否在错误信息里列出当前生效的名单；关闭后只说明被拒路由，不暴露其余模型名。 |
| `recentDenialLimit` | number | `0` | 内存里保留最近 N 条拒绝记录（0 = 不记录）；只活在进程内存里，绝不落盘。 |
| `auditDedupeMs` | number | `0` | 同一个 agent + 路由在此时间窗（毫秒）内只记一条审计日志（0 = 不去重），避免刷屏。 |
| `enforcement` | enum | `"agent-created"` | 校验点：`agent-created`（契约稳定、覆盖 workflow，但被拒会留一个空 session 记录）/ `start-activation`（agent 构造前拒绝、零残留，依赖 internal/get）/ `both`（两处都校验）。 |
| `replaceListModelsTool` | boolean | `false` | 用本插件实现的 `list_subagent_models` 取代官方工具：按当前官方设置列出/查询模型，而不是按会话快照；建议与 `replaceSubagentTool` 同开。 |
| `replaceSubagentTool` | boolean | `false` | 用本插件实现的 `subagent` 取代官方工具；开启后直接走 `startActivation`，绕开会话快照，新模型立即可用；关闭则保留官方工具。 |
| `auditEveryStep` | boolean | `false` | 在每一步模型调用时检查路由是否在白名单内，只记录不拦截（此时拒绝会导致「创建成功却立刻失败」，故只写 host 日志）。 |

> 原第 13 项 `cwd` 设置已删除：`cwd` 不再是一个设置项，替身 `subagent` 工具的 `cwd` 参数现在始终可用，无需先开启某个设置。

## 已知限制 / 注意事项

### 0.3.x 上的静默放行（未修复，见页首说明）

根因是注册生命周期，不是判定逻辑：`registerReplacement()` 把替身工具注册进 `agent.ctx`，
插件重载不会带走它，于是 Agent 继续调用旧版本的闭包。`stress.mjs` 在单进程内完成注册与断言，
覆盖不到这种「跨两次 apply」的残留——这也是它一直没被测试抓到原因。


- **vendored 依赖**：`node_modules/@deepseek-ai/schemastery` 与 `@deepseek-ai/cosmokit` 随包附带（见 `VENDORED.md`），只能用 `link:` 安装；`npm pack` / 仓库安装会丢掉 `node_modules` 导致配置表单失效。升级 DSH 后需从新 `app.asar` 重新提取对齐版本。
- **执行点有取舍**：`agent-created` 被拒会留下一个空 session 记录；`start-activation` 依赖内部 `internal/get` 服务，可能在未来 DSH 版本变动；按需选择 `both`。
- **替换工具仅覆盖 `subagent`**：`subagent_fork` 因 provider 语义不同刻意不替换；`tools/pre-execute` 层仍会对官方 `subagent_fork` 给出拒绝说明，但它本身不会被替身工具接管。替身工具支持 `cwd` 参数（始终可用），但不支持 `fork` provider。
- **官方白名单读取依赖 `subagentModelSelection` 服务**（兼容 0.3.x 的 `allowedRoutes()` 与 0.2.x 的 `current()`）；服务不可用、官方 `enabled` 未开启（`enabled !== true`）或其 `current()` 抛错时，本次**不施加任何限制**（fail-open），并通过 `ctx.logger` 单次告警。
- **拒绝记录不落盘**：`recentDenialLimit` 只影响内存缓冲，重启即清空——这是刻意设计（模型名属于隐私）。`guard_selfcheck` 读取的拒绝计数同样只反映当前进程内存。
- `guard_selfcheck` 只报告状态、不修改任何配置或队列；即使某个配置引用或服务损坏，其外层捕获也保证它不会抛错（会以 `ok:false` 的 check 呈现）。

## 与同类的差异

DSH 生态里「管子智能体模型」的插件不止一个，但方向并不相同：

| 项目 | 机制 | 与我们的差别 |
|---|---|---|
| `ccsert/dsh-subagent-hub` | 具名预设 + 路由表守卫，派发前拒绝越界；也读官方 `allowedModels` | 定位更偏「按预设组队」，我们只做单一判定 |
| `643048695/dsh-subagent-role-router` | 白名单外的模型**替换成允许的**，并支持运行中换模型 | 我们**拒绝并说明原因**，不做静默替换 |
| `CypherNaught-0x/DSH-Subagent-Model-Router` | 按能力标签自动选优 | 目的相反：它选优，我们守门 |
| `Funny1Potato/dsh-outsourcing-expert` | preset 层面强制外包，并先侦察可用模型 | 提示层引导，不是运行时强制 |

**最实在的一条差异**：可选地替换官方 `subagent` 工具，直接走 `ctx.subagents.startActivation()`，绕开会话快照。上面这些项目都在「会话快照生效之前」的路由层做文章，没有正面处理「旧会话里 `subagent` 的工具 schema 已经冻结、新上架的模型根本传不进去」这个限制。

另外两条是设计取向，不是能力差异：

- **不维护自己的名单**：放行依据只有 DSH 官方设置里的 `allowedModels`，每次派发实时读取，因此官方那边改了模型立刻生效。
- **拒绝留痕**：把「父路由 → 子路由 + 原因」记在内存里，并展示在设置页的表格中，方便回答「刚才那次为什么被拒」。

## 安全说明（哪些操作有破坏性）

- 本插件**不删除文件、不联网、不执行 shell**；最坏影响是拒绝一次子智能体派发（在 `tools/pre-execute` 返回 `kind:'deny'`，或替换工具的 `execute` 抛错）。`guard_selfcheck` 只读。
- 两个替换开关都是**屏蔽官方全局工具并注册同名替身工具**（scoped 影子实现）：插件加载时对已存在的 agent 补齐一次，之后新建的 agent 在 `agent/created` 时安装。若开关是在会话运行中从设置页打开的，已存在的 agent 不会重新补齐，需要新开会话或新建 agent 才生效。
- 开启 `replaceSubagentTool` 会**屏蔽官方全局 `subagent` 工具并注册自己的替身工具**，插件加载时已开启的情况下影响所有 agent（含当前会话已存在的 agent）。替身工具只支持 `spawn` provider，不支持 `fork`；如依赖 fork 语义，请保持关闭。
- 关闭 `strict` 会让整段守卫失效、所有路由放行；`enforcement`/白名单设置仍在但不起作用，请勿误以为仍受保护。
- `includeAllowedListInError:true` 会在拒绝信息里列出允许的模型名；若不愿暴露模型名，请关闭。

## License

MIT © 2026 a-molecule-of-ATP。详见 [LICENSE](LICENSE)。

---

**English summary:** A DeepSeek Harness plugin that gates subagent delegation by provider/model allow-list, covering both the official `subagent` tool and workflow `agent()` calls. It can optionally replace the official `subagent` tool so newly published models work in old sessions, provides audit logging plus in-memory denial records (never persisted), and adds a read-only `guard_selfcheck` diagnostic tool with an optional `route` ("provider/model") argument. It registers no new business tool; eight volatile settings control the enforcement point, error verbosity, auditing and tool replacement — the allow-list itself comes from DSH's own subagent model selection, not from this plugin. Link-installed with vendored Schemastery; licensed MIT.
