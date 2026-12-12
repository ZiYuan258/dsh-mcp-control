# 项目状态

**当前版本：1.2.2**
**状态：** 已在本机桌面 profile 上安装并实测运行
**上游：** [`dsh-mcp-toggle`](https://www.npmjs.com/package/dsh-mcp-toggle) v1.0.1（已停更）

**宿主版本验证记录：** DSH 44.0.0 ✅（首次全链路实测）｜ DSH 44.7.0 ✅（2026-10-17 复验：
路由存活、开关往返 207→0→207、备份文件带序号落盘、真实 `applyEntryPatches` 复跑零警告、
`include:mcp-control` 条目 active、65/65 测试通过。44.7.0 的 `dsh-mcp-client` 仍是急切全量注册，
无懒加载路径——「关掉=真省」的前提未变）｜ DSH **0.2.1-rc.3** ✅（2026-10-27 复验：
`cordis-plugin-include` 1.0.10 / `cordis-plugin-loader` 1.0.6 / `dsh-mcp-client` 0.2.1-rc.3 三个
模块与 44.7.0 时期的 dump **逐字节相同**（sha256 前 16 位全等），`applyEntryPatches` 仍在
`cordis-plugin-include/lib/index.js:56` 并照旧导出；真实 applier dry-run → `warnings: 0`、
`row resolved: YES`、`disabled: true`、`name`/`config` 原样、home patch 逐字节未变、
二次 toggle 恰好一行 override；84/84 测试通过；面板路由 200。**结论：无需适配。**）
｜ DSH **0.2.1-rc.5** ✅（2026-10-30 复验：DSH 把 Harness 模块**重新打包回** `resources/app.asar`，
所以上游源码不能再当普通目录读——复验脚本改用 `ELECTRON_RUN_AS_NODE=1` 启动以便 asar 感知的 fs 能进去。
`cordis-plugin-include` 1.0.10 与 `cordis-plugin-loader` 1.0.6 与旧 dump **逐字节相同**；
`dsh-mcp-client` 升到 0.2.1-rc.5，整个模块**只差一处 7 行**——给 `resources/list` 与
`resources/templates/list` 加服务器能力判断（服务器未声明 `resources` 能力时返回空列表而不是抛错），
不碰 `publicToolName` 的 `mcp__<serverName>__<rawName>`、不碰 `serverName` 配置 schema、不碰条目形状；
`applyEntryPatches` 仍在 `cordis-plugin-include/lib/index.js:56` 并照旧导出；真实 applier dry-run →
`warnings: 0`、`row resolved: YES`、`disabled: true`、`name`/`config` 原样、home patch 逐字节未变、
二次 toggle 恰好一行 override；84/84 测试通过；面板路由 200 且 `panelEntry` 跨重启存活；
`sidebar.panellist` 占用者 `mcp-control` order 21 active、`plugins.bundle.config` 键
`dsh-mcp-control` active、loader 条目 `include:mcp-control` fiberPhase `active`。
rc.5 还新增了 profile 层 `profile:headless`——`inspectLayers` 是 `readdir($DSH_HOME/profiles)`
动态枚举的，所以自动认到，不需要改代码。**结论：无需适配。**）
｜ DSH **0.2.2-rc.1** ✅（2026-11-06 复验：两个 Cordis 模块终于动了——`cordis-plugin-include`
**1.0.10 → 1.1.0**（8606 B → 23265 B）、`cordis-plugin-loader` **1.0.6 → 1.1.0**（24077 B → 28635 B），
内部大改（新增 `ConfigFileError`、journal 与持久化）。**但公开契约没变**：`include` 1.1.0 把函数
改名成 `applyPatches`，却**仍以 `applyEntryPatches` 导出**（`export { … applyPatches as applyEntryPatches … }`），
所以本插件的 import 一行都不用改；`loader` 的 `entries()`、`resolve(id)`、
`entry.update(options, create, force)` 签名原样。`dsh-mcp-client` 升到 0.2.2-rc.1 但与 rc.5 dump
**逐字节相同**。`dsh-tools` 仍有 `schemas()`。真实 applier dry-run → `warnings: 0`、
`row resolved: YES`、`disabled: true`、`name`/`config` 原样、home patch 逐字节未变、二次 toggle 恰好
一行 override；84/84 测试通过；面板路由 200 且 `panelEntry` 跨重启存活；四个槽位 live：
`sidebar.panellist` 的 `mcp-control` order 21 active、`main` 键 `mcp-control` active、
`plugins.bundle.config` 键 `dsh-mcp-control` active、`settings.section` 里**没有** `mcp-control`
（座位在侧栏，互斥成立）。**结论：无需适配，代码零改动。**）
｜ DSH **0.2.2-rc.2** ✅（2026-11-12 复验：`cordis-plugin-include` 1.1.0 与 `cordis-plugin-loader`
1.1.0 与 rc.1 时期 dump **逐字节相同**（23265 B / 28635 B，sha256 前 16 位 `067dbc75da6d18e2` /
`4f0a93a1ef5bb09b`），`applyEntryPatches` 仍以别名导出。**只有 `dsh-mcp-client` 变了**：
0.2.2-rc.1 → 0.2.2-rc.2，35189 B → 59920 B（+24731），是传输生命周期的一次内部重写
（新增 `McpGeneration` 代际对象：`lifetime` AbortController、`pending` 任务集、`closed`
延迟确认、`closeTimeoutMs` 预算，以及把「失败代际能否确认传输已关闭」作为重连前提——
rc.1 已经因为重叠 server 进程而主动停重连，rc.2 把这套逻辑结构化）。
**但本插件读到的每一条接口都没动**：`publicToolName(serverName, rawName)` 与 rc.1 逐字符相同
（仍是 `` `mcp__${serverName}__${rawName}` ``，超长/非法才替换字符并追加 12 位 sha256），
`SERVER_NAME_PATTERN = /^[A-Za-z0-9_-]{1,32}$/` 未变（与本插件 `lib/patch.js` 的副本一致）、
Config schema 仍是 stdio / streamable-http 两支、`ctx.tools.register` 仍返回 disposer 且
`previous.values().forEach(dispose)` 的注销路径原样（「关掉=真注销」前提未变）、rc.5 加的
`resources` 能力守卫仍在（`lib/index.js:1103`）、配置里新增的三个字段
（`startupTimeoutMs` / `closeTimeoutMs` / `expandTemplates`）全是**可选增量**，本插件从不写它们。
HMR 侧也照旧：`dsh-hmr@0.2.2-rc.2` 仍在 `watchConfig` 里监听
`[profile.patchPath, join(profile.home, 'cordis.patch.yml')]` —— 安装/卸载「写补丁文件即可热生效」
的路径成立；`dsh-app-boot` 的补丁层顺序（bundle → profile → home → overlays）未变；
`dsh-tools` 仍有 `schemas()`；`dsh-client-modules` 仍提供 `/plugins` 前缀路由与 `fetchBundle`。
实测：**153/153 测试通过**；面板路由 `GET /` 401、`GET /mcp-control/api` 200；live 快照
`panelEntry: sidebar` 跨重启存活、`orphaned: []`、三个 server 的 `inFile` 判定正确
（home 层两个 `true`、profile 层的 `windows-mcp-bridge` `false`）；真实 applier dry-run →
`warnings: 0`、`row resolved: YES`、`disabled: true`、`name`/`config` 原样、home patch 逐字节未变、
二次 toggle 恰好一行 override；四个槽位 live：`sidebar.panellist` 的 `mcp-control` order 21 active、
`main` 键 `mcp-control` active、`plugins.bundle.config` 键 `dsh-mcp-control` active、
`settings.section` 里**没有** `mcp-control`（座位在侧栏，互斥成立）；loader 条目
`include:mcp-control`（patchId `mcp-control`）在 `Config.listConfigs` 里可见。
**结论：无需适配，代码零改动。**）
｜ DSH **0.2.2-rc.5** ✅（2026-11-19 复验：`app.asar` 209,083,008 B，`app.asar.unpacked` 里仍然只有
原生依赖，`@deepseek-ai` 的 338 个包全在 asar 内，所以复验继续走 `ELECTRON_RUN_AS_NODE=1`。
**三个依赖模块与 rc.2 基线逐字节相同**——`cordis-plugin-include` 1.1.0 仍是 23265 B
`067dbc75da6d18e2`、`cordis-plugin-loader` 1.1.0 仍是 28635 B `4f0a93a1ef5bb09b`、
`dsh-mcp-client` 0.2.2-rc.5 仍是 59920 B `879b2364e2856362`（即 rc.2 那次传输生命周期重写之后，
上游再没动过它）。`dsh-hmr`（61063 B `d4990a34a9874f94`）、`dsh-app-boot`（227100 B
`a8d2138bb274bd98`）、`dsh-tools`（27559 B `bf71a6ce1e95c5df`）三个也逐字节未变，
`watchConfig` 仍监听 `[profile.patchPath, join(profile.home, 'cordis.patch.yml')]`，
补丁层顺序仍是 bundle → profile → home → overlays——安装/卸载「写补丁文件即热生效」的路径成立。
实测：**153/153 测试通过**；`GET /` 401、`GET /mcp-control/api` 200；`?view=calls` / `?view=scan` /
`?view=catalog&q=filesystem` 三个新视图全 200；live 快照 `panelEntry: sidebar` 跨重启存活、
`orphaned: []`、三个 server 的 `inFile` 判定正确（home 层 rea/atta `true`、profile 层
`windows-mcp-bridge` `false`）；真实 applier dry-run → `warnings: 0`、`row resolved: YES`、
`disabled: true`、`name`/`config` 原样、home patch 逐字节未变、二次 toggle 恰好一行 override；
四个槽位 live：`sidebar.panellist` 的 `mcp-control` order 21 active、`main` 键 `mcp-control` active、
`plugins.bundle.config` 键 `dsh-mcp-control` active、`settings.section` 里**没有** `mcp-control`
（座位在侧栏，互斥成立）。**结论：无需适配，代码零改动。**
rc.5 顺带确认了两件上游动向，都不要求本插件改代码：① 新增 `@deepseek-ai/dsh-mcp-manager`
（Service 包，`ctx.mcpManager`，见「已知边界」）② `@deepseek-ai/dsh-mcp-resources` 的三个共享工具
`list_mcp_resources` / `list_mcp_resource_templates` / `read_mcp_resource` **不带 `mcp__` 前缀**，
所以本插件的 `summarizeSchemas` 天然不计入它们，不会把宿主工具误算成某个服务器的开销。）
｜ DSH **0.3.0-rc.1** ✅（2026-12-12 复验：minor 跳变。`app.asar` 209,083,008 B → 243,496,048 B，
asar 内 `@deepseek-ai` 338 → 392 个包。两个 Cordis 模块再跳一次大版本：`cordis-plugin-include`
**1.1.0 → 1.2.0**（23265 B → 32012 B）、`cordis-plugin-loader` **1.1.0 → 1.2.0**（28635 B → 39511 B），
`dsh-mcp-client` **0.2.2-rc.5 → 0.3.0-rc.1**（59920 B → 118497 B）。
**公开契约仍然没变**：`applyPatches` 仍以 `applyEntryPatches` 导出，`routeJournal` / `PatchIndex` /
`Entry#update` / `EntryTree#commit` 都在，`publicToolName` 仍是 `` `mcp__${serverName}__${rawName}` ``，
`SERVER_NAME_PATTERN` 仍是 `/^[A-Za-z0-9_-]{1,32}$/`，`syncTools → listTools({cacheMode:"refresh"}) →
ctx.tools.register` 的急切全量注册与 disposer 注销路径原样（「关掉=真注销」的前提未变）。
**两处真变化，一处要改代码：**
① `ctx.tools.schemas()` **被删除**，换成 `ctx.tools.getAll(scope?)`，返回 `ToolDefinition[]`
（`ToolDefinition extends ToolSchema`，`name` / `description` / `parameters` 字段一致，
`parameters` 本来就是 lossless JSON，不需要再投影）。本插件原来那句
`typeof tools.schemas === 'function'` 守卫不报错、只静默降级成 0——**面板还在、数字全成 0**，
比崩掉更难发现。已改成优先 `getAll()`、保留 `schemas()` 作旧版兜底，
`dsh.requires` 同步改成 `ctx.tools.getAll`，README×2 与 `docs-parity` 的共享事实串一起改。
② `applyPatches` 的返回值从数组变成 `{ data, index }`（`PatchIndex` 构造签名从 `(patches)` 变成
`(owners, keys)`，`entry(id)` / `key(id, key)` / `fileOwned` 语义未变）。本插件**运行时不 import 它**，
只有 `dev/artifacts/.verify-applier.js` 受影响，已改成读 `.data`。
③ 行为变化但不用改代码：`dsh-host-webserver` 新增 `webserver/authorize` 鉴权，**未声明 `auth` 的路由
默认 `required`**，于是 `GET /mcp-control/api` 从 200 变成 401（`/nonexistent-xyz` 仍 404，说明路由
照样注册上了）。鉴权实现在 `dsh-client-connection`：`isTrustedApiRequest` 只查 Host（回环/绑定地址/
可信列表）、`sec-fetch-site` 不是 `cross-site`、Origin 同源，**与路径无关**；凭证走
`connection.authentication` 的 cookie。浏览器同源 `fetch` 默认 `credentials: same-origin` 会带 cookie，
所以面板自身不受影响；受影响的是用 `curl` 验收的手法（现在要用进程内路由探针）。
实测：`getAll()` 路径经进程内路由探针验证 → `mcpToolCount: 2`、`mcpSchemaBytes: 177`、
`mcpEstTokens: 44`，非 `mcp__` 的 `read` 未计入，per-server 与总计一致；四个视图与六个 POST 动作
全部按预期；真实 applier dry-run → `warnings: 0`、`row resolved: YES`、`disabled: true`、
`name`/`config` 原样、home patch 逐字节未变、二次 toggle 恰好一行 override；**153/153 测试通过**；
四个槽位 live 与 loader 条目 `include:mcp-control` 状态不变；`$DSH_HOME/cordis.patch.yml`
sha256 全程未变。**结论：需适配一处（`tools.getAll`），已完成。**）

---

## 一句话

在 DSH 的设置里开关每一个 MCP 服务器，**看清它每轮吃掉多少 token**，
并把选择写进声明式补丁层，重启后依然生效。

## 已经到了哪一步

| 能力 | 状态 | 证据 |
|---|---|---|
| 按 loader 条目枚举 MCP 服务器（全部层） | ✅ 实测 | 面板列出 `include:rea-mcp`，`layer: home` |
| 成本统计（工具数 / 字节 / 折合 token / 分项） | ✅ 实测 | `207 工具 / 766,054 B / 191514 token` |
| 单条开关，且**真正注销**工具 | ✅ 实测 | 关闭后 `tools: 0`；重开后 `tools: 207` |
| 落盘为覆盖行，重启后生效 | ✅ 实测 | `cordis.patch.yml` 286 B → 319 B，单条覆盖行 |
| 写前备份 + 自动清理（保留 10 份） | ✅ 实测 | `backupPath` 字段；单测覆盖 |
| 备份名带序号，同毫秒不互相覆盖 | ✅ 测试 | `backupNameFor` 单测 + 连续 4 次写入留下 4 份不同文件 |
| 幂等写路径（同态不写文件） | ✅ 测试 | 同态返回 `mode: 'unchanged'` / `changed: false` |
| 批量启用 / 停用 | ✅ 已实现 | `POST {"action":"disable-all"\|"enable-all"}` |
| 中英双语界面与文档 | ✅ 已实现 | `docs-parity` 测试守卫 |
| 补丁语义测试（金丝雀） | ✅ 已用真实模块验证 | 真实 `applyEntryPatches` → `warnings: 0` |
| 面板在设置里挂载 | ✅ 实测 | `settings.section` 占用者 `mcp-control`（默认座位，order 70；v1.1.0 起可改到侧栏） |
| 面板入口可换座位（侧栏 / 设置页） | ✅ 测试（20 项） | `panel-entry.test.mjs`；两座位互斥、偏好存 `state.json`、侧栏座位下面板自己滚 |
| 调用记录（谁真被调用 / 耗时 / 失败率） | ✅ 测试（13 项） | `calls.test.mjs`；只记 `mcp__*` 与 `skill`，结算时才写盘 |
| 从别的 MCP 客户端扫描导入 | ✅ 测试（11 项） | `scan.test.mjs`；白名单十个路径，含隐私边界用例 |
| 官方目录搜索 | ✅ 测试（14 项） | `catalog.test.mjs`；只接 `registry.modelcontextprotocol.io` |
| 安装 / 卸载服务器（写进补丁文件） | ✅ 测试（17 项） | `patch.test.mjs`；三层删除守卫，装一次再卸一次逐字节还原 |
| 服务器视图里显示「已写入但未挂载」的行 | ✅ 测试（5 项） | `servers-view.test.mjs`；安装后若宿主还没挂上，行不会凭空消失，可直接删除 |

## 已知边界（不是 bug，是范围）

- **粒度是服务器，不是工具。** 想只关掉一个服务器里的一部分工具，用工具级拦截那类方案。
- **`estTokens = bytes / 4`**，通常 ±15%。用于排序与量级判断，不用于对账。
- **只统计模型可见投影**（`name` + `description` + `parameters`）。MCP 的
  `outputSchema` 不进上下文，因此不计。
- **只统计 `mcp__<server>__` 前缀的工具。** 不带这个前缀的共享工具（例如 rc.5 起 DSH 自带的
  `list_mcp_resources` / `list_mcp_resource_templates` / `read_mcp_resource`）不属于任何 MCP 服务器，
  因此不计入任何服务器的开销，也不会被误算成一个服务器。
- **不管理"别人写的"服务器定义**：开关只改 `disabled:`；安装/卸载只碰本插件自己追加的
  `- insert:` 块与对应覆盖行。宿主的行一个字节不动。
- **客户端半冷加载**：改 `client.js` 后要重新 `add` 并硬刷新页面。
  宿主的 HMR 只跟踪它自己的 patch 文件，不跟踪本插件目录里的源码。
- **不接管上游 0.2.2 起的 `ctx.mcpManager`。** DSH 0.2.2 起自带
  `@deepseek-ai/dsh-mcp-manager`（Service 包，`ctx.mcpManager`）：它从 `Config.servers`（设置页驱动的
  volatile 配置）与插件 `register()` 两个来源维护一队 `dsh-mcp-client` 实例，提供运行时状态、
  `restart` / `probe` / `watch`。**它管的是"运行中的实例"，本插件管的是"补丁文件里的行"**——
  后者才是 `git diff` 看得见、重启后仍在、卸载后不留痕的那份真相。两者可以并存（同一份
  home 补丁照样被 `dsh-hmr` 监听并 reconcile），但本插件不会把自己装的服务器登记到
  manager 的 volatile 配置里：那会让同一件事有两个权威，其中一个还落在 `$DSH_HOME` 之外看不见。
  ⚠️ 两者共用同一个 `serverName` 命名空间：`dsh-mcp-client` 的重复名检查按 **scope** 记账
  （`scopeOf(ctx) ?? ctx.root`，见 `lib/index.js:1473-1479`），manager 的实例经
  `ownerContext.plugin(McpClient, …)` 挂在 manager 的 fiber 下也是 root scope——所以同一个
  `serverName` 两边各写一次，后挂的那个会抛
  `mcp-client: serverName "x" is already in use by another mcp-client instance`。
  复制配置时要改 `serverName`，不能只改 id。

## 与本机环境的关系

本插件是在**本机桌面 profile** 上开发并实测的。

- 插件源目录：`~/.dsh/plugins/dsh-mcp-control`
- **装进 profile 的形态要量，不要假设。** 实测两种都存在，行为不同：
  `link:<目录>` → `node_modules` 里是**符号链接**，源码即运行物，`files` 不参与过滤；
  `file:<目录>` → 是**经 `files` 白名单过滤的副本**，改源码必须重新 `add` 一次。
  本机当前是 `link:`（`readlinkSync` 可验），所以改源码立刻到位，
  但宿主侧的 ESM 缓存仍需重启 DSH 才重新求值——见 `AGENTS.md` 的 Install / reload。
- 被实测的服务器 `rea` 是 HOME 层的一行 `@deepseek-ai/dsh-mcp-client`。

## 1.2.2 为什么是这个号

补丁位 +1（`RELEASING.md` 的表格：`index.js` 行为变化、`package.json` 的 `dsh.requires` 变化 →
补丁位 +1）。这一版只做一件事：让 token 估算在 DSH 0.3.0 上恢复工作。

0.3.0 删掉了 `ctx.tools.schemas()`，换成语义等价但名字不同的 `ctx.tools.getAll()`。原来的守卫
`typeof tools.schemas === 'function'` 不会报错，只是静默返回 0——面板照常打开、每个服务器都显示
`0 个工具 / 0 token`，和一个真的没有工具的服务器长得一模一样。**这种"看起来正常"的降级比崩掉更难
发现**，所以现在优先 `getAll()`、保留 `schemas()` 作旧版兜底，一个构建同时跑在两代宿主上。

HTTP API、补丁语义、开关行为、安装/卸载、调用记录、四个视图全部一字未改，测试数仍是 153，
所以是补丁号而不是 minor。

## 1.2.1 为什么是这个号

补丁位 +1。这一版只修一个缺陷：面板入口切到「仅侧栏」以后，页面**滚不动**——内容被裁掉，
滚轮没有可滚的东西。原因是 `main` 槽的宿主 `.mainPanel` 只有 `flex: 1; min-height: 0`，
**没有 `overflow`**，而它的祖辈 `.centerCol` 是 `overflow: hidden`：那个座位里没有任何人
替面板滚。设置页座位相反，节内容已经在一个 `overflow-y: auto` 的容器里，所以同一个页面
在两个座位下的表现不同。

HTTP API、补丁语义、开关行为、token 估算、安装/卸载、调用记录全部一字未改，所以是补丁号
而不是 minor。新增 1 项测试覆盖「哪个座位负责滚」，总数 152 → 153。

## 1.2.0 为什么是这个号

按 `RELEASING.md` 的版本策略，**只有插件行为变化才动版本号**。1.2.0 是一次
功能增量（三块新能力 + 一个新 API 视图族 + 四个新 POST 动作），旧的 HTTP 形状
和补丁语义**一个字没改**，所以是 minor 而不是 major。

三块的来源与取舍见 `DECISION.md` 子决策 7：调用记录、配置扫描导入、目录搜索
来自 [`dsh-overall-mcp`](https://github.com/YunzhouLi-hub/dsh-overall-mcp)，
**但它的核心机制没抄**——它用运行时 `ctx.plugin(mcpClient)` 动态挂载，装的东西
不进补丁文件；这里选择写补丁文件 + 让 DSH 自己的 HMR 热应用。

## 下一步（有意未做）

按优先级：

1. **回环端口的令牌校验。** 目前路由完全依赖宿主 web server 的绑定。
   若有人把回环端口转发出去，本路由没有额外防线（见 `SECURITY.zh.md` 第 6 节）。
2. **历史趋势。** 调用记录现在只回答"谁在用"，不回答"这个服务器被关了多久"。
3. **工具级开关。** 需要另一条缝（作用域拦截），且不落盘——
   要做得对，得先解决"重启后由谁重新施加"的问题。
4. **`outputSchema` 的可选统计。** 现在刻意不计（它不进上下文）。
   但如果用户想评估"这个 MCP 自描述得有多浪费"，它是个有用数字——
   前提是把"不进上下文"这件事说清楚，不能混进 token 估计里。
5. **更多目录源。** Smithery 实测 500，awesome-mcp-servers 只是链接集合。
   接一个半能用的源不如不接。

## 不做

见 `DECISION.md` 的"明确不做的事"一节。摘要：
不做"隐藏但保持注册"的模式（省不了 token 却显示省了）、
不做工具级开关、不管理别人写的服务器定义（只管本插件自己装的那些）、不读连接器私有记录、
不自动关闭服务器、不整文件重写 patch、不用 `EntryTree.update`、不加构建与依赖、
不用运行时 `ctx.plugin` 挂载（装的东西必须进补丁文件）。
