# v1.2.2 — 宿主删了一个 API，token 估算静默归零

[English](#english) | 中文

**这是一个兼容性修复版。** DSH 0.3.0 把 `ctx.tools.schemas()` 删掉了，换成语义等价但名字不同的
`ctx.tools.getAll()`。本插件原来那句 `typeof tools.schemas === 'function'` 的守卫不会报错——
它只是让整段统计**静默跳过**。结果不是崩溃，而是每个服务器都显示「0 个工具 / 0 token」，
和一个真的没有工具的服务器长得一模一样。

面板还在、开关还能用、补丁文件照样写对，所以这个缺陷只能靠**对着数字看**才发现：
`rea` 有 207 个工具、值 19 万 token，面板却说 0。

---

## 改了什么

### 1. 工具表改从 `ctx.tools.getAll()` 读

0.2.x 提供的是一个投影：`schemas()` 把定义裁成 `name / description / parameters`。
0.3.0 不再投影，`getAll(scope?)` 直接返回 `ToolDefinition[]`——`ToolDefinition` 继承
`ToolSchema`，本来就带这三个字段，而且 `parameters` 是**无损 JSON**（宿主自己会校验
「must be lossless JSON before schema projection」）。所以量法不用变，只是取数的地方换了。

改法是先看新版、留旧版兜底，一个构建同时跑在两代宿主上：

```js
const readTools =
  typeof tools?.getAll === 'function'
    ? () => tools.getAll()
    : typeof tools?.schemas === 'function'
      ? () => tools.schemas()
      : null
```

`package.json` 的 `dsh.requires` 里 `ctx.tools.schemas` 也一并改成 `ctx.tools.getAll`。

### 2. 顺带修掉一个只影响验收脚本的变化

`cordis-plugin-include` 1.2.0 把 `applyPatches` 的返回值从**数组**改成 `{ data, index }`
（`PatchIndex` 的构造签名也从 `(patches)` 变成 `(owners, keys)`，三个查询方法语义未变）。

本插件运行时不 import 它——补丁文件是自己按行改的，这一点是有意的，见 `DECISION.md`
子决策 1。受影响的只有 `dev/artifacts/` 里那个跑真实 applier 的验收脚本，改成读 `.data` 即可。

### 3. 宿主的路由默认开始要鉴权（本插件不用改代码）

`dsh-host-webserver` 0.3.0 新增 `webserver/authorize`：**没声明 `auth` 的路由默认 `required`**。
于是 `GET /mcp-control/api` 从 200 变成 401。路由并没有掉——访问一个不存在的路径仍然是 404。

鉴权实现在 `dsh-client-connection`：它先查请求来源（Host 必须是回环、绑定地址或可信列表；
`sec-fetch-site` 不能是 `cross-site`；有 `Origin` 时必须同源），**这一步与路径无关**；然后才验
cookie 凭证。浏览器同源 `fetch` 默认 `credentials: 'same-origin'` 会带 cookie，所以面板自身
不受影响，也不需要声明任何 `auth`——把它设成 `anonymous` 反而是安全上的降级。

真正受影响的是**用 `curl` 验收**这个手法。现在改走进程内路由探针：给 `apply()` 一个假上下文，
让 `webServer.register` 捕获真实 handler，再挂到回环端口上用真 `fetch` 打——鉴权层不参与，
但 handler 完全是线上那一份。

## 没改什么

HTTP API 的形状、补丁语义、开关行为、备份、安装/卸载的三层删除守卫、调用记录、扫描导入、
目录搜索，全部原样。测试数仍是 153，没有新增——这次没有新行为，只是把被删掉的接口接回去。

## 升级

源码即生效（profile 里是 `link:` 规格），重启 DSH 后 token 数字会重新出现。
如果你还停在 0.2.x，`schemas()` 兜底分支会继续生效，行为与 1.2.1 一致。

## English

**A compatibility fix.** DSH 0.3.0 removed `ctx.tools.schemas()` and replaced it with
`ctx.tools.getAll()` — same meaning, different name. The plugin's old guard,
`typeof tools.schemas === 'function'`, does not throw; it makes the whole cost pass
**silently skip**. The result is not a crash but every server reporting "0 tools / 0 tokens",
which looks exactly like a server that genuinely offers nothing.

The panel still opens, toggles still work, and the patch file is still written correctly, so
the only way to notice is to compare the numbers: `rea` has 207 tools worth about 191k tokens,
and the panel claimed zero.

### What changed

**1. The tool table now comes from `ctx.tools.getAll()`.** On 0.2.x the host offered a
projection: `schemas()` trimmed each definition to `name / description / parameters`. On
0.3.0 `getAll(scope?)` returns `ToolDefinition[]` directly — `ToolDefinition` extends
`ToolSchema`, so those three fields are already there, and `parameters` is **lossless JSON**
(the host itself enforces "must be lossless JSON before schema projection"). The measurement
is unchanged; only where it reads from moved.

The fix prefers the current API and keeps the old one as a fallback, so one build runs on
both host generations. The `ctx.tools.schemas` entry in `package.json`'s `dsh.requires`
became `ctx.tools.getAll`.

**2. A change that only touched a verification script.** `cordis-plugin-include` 1.2.0
returns `{ data, index }` from `applyPatches` instead of the array itself, and `PatchIndex`
now takes `(owners, keys)` instead of `(patches)` — its three query methods are unchanged.

The runtime never imports that function on purpose: the patch file is edited line by line,
which is the decision recorded as sub-decision 1 in `DECISION.md`. Only the acceptance
script under `dev/artifacts/` was affected, and it now reads `.data`.

**3. Host routes now require authentication by default — no code change needed here.**
`dsh-host-webserver` 0.3.0 adds `webserver/authorize`, and a route that declares no `auth`
now defaults to `required`. `GET /mcp-control/api` therefore answers 401 instead of 200.
The route is still registered — an unknown path still answers 404.

The check lives in `dsh-client-connection`: it first inspects the request source (Host must be
loopback, the bind address, or an explicitly trusted authority; `sec-fetch-site` must not be
`cross-site`; an `Origin`, when present, must be the same authority) — and that step is
**independent of the path** — then verifies the cookie credential. A same-origin `fetch`
sends the cookie by default, so the panel is unaffected and needs to declare no `auth` at
all; setting it to `anonymous` would only weaken security.

What genuinely changed is the habit of checking the route with `curl`. The route probe now
runs in process: `apply()` gets a fake context whose `webServer.register` captures the real
handler, the handler is bound to a loopback port, and real `fetch` requests hit it — the
authorization layer steps aside while the handler stays byte-for-byte the shipped one.

### What did not change

The HTTP API shape, patch semantics, toggle behaviour, backups, the three-layer removal guard
for install/uninstall, the call log, config scanning, and catalog search are all untouched.
The test count stays at 153 — this release adds no behaviour, it reconnects an interface the
host deleted.

### Upgrading

Source takes effect directly (the profile uses a `link:` spec); restart DSH and the token
figures come back. If you are still on 0.2.x, the `schemas()` fallback keeps working and
behaviour matches 1.2.1.
