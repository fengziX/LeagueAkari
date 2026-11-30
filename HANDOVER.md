# HANDOVER.md — 本仓库的本地自定义改动

> 这是 `fengziX/LeagueAkari`，**上游 `LeagueAkari/LeagueAkari` 的 fork，带本地自定义功能**。
> 上游文档只描述原版；照着原版改会踩到本文件列出的坑。
>
> 阅读顺序：`AGENTS.md`（架构）→ `docs/coding-style.md`（代码风格，权威）→ 对应的
> `.agents/skills/league-akari-*`（动 shard / UI / SGP 前必读）→ **本文件**。

---

## 1. 和上游的差异

只有一个新功能 + 一类窗口故障修复，其余都是跟随上游。

| 内容 | 引入提交 | 主要位置 |
| --- | --- | --- |
| 胜率队提醒（独立弹窗） | `0654acb6` → `0b91d39d` → `3cf77e4d` | `src/main/shards/ongoing-game/win-rate-team-alert-controller.ts`、`src/main/shards/window-manager/win-rate-team-alert-window/`、`src/renderer/src-win-rate-team-alert-window/` |
| 战绩页跟随窗口宽度 | `0084e3a4` | `PlayerTab.vue` 第一行容器 |
| 窗口白屏 / 白框修复 | `1c4f0c56` `e3e7bc32` `17d49eb5` `2d9d7851` | `src/main/shards/window-manager/base-akari-window.ts` |
| CI 只构建 Windows | `cd751012` | `.github/workflows/ci-release.yml` |

**上游没有的东西**：第 5 个渲染窗口（Win Rate Team Alert）、`repaintResizeNudge` 选项、
`_probeRenderedContent()` / `_healBlankContent()`、`WinRateTeamAlertDisplayPayload` 类型。

---

## 2. 定位地图

| 想改什么 | 改哪里 |
| --- | --- |
| 弹窗尺寸 / 最小尺寸 | `win-rate-team-alert-window/window.ts` 的 `BASE_WIDTH` `BASE_HEIGHT` `MIN_WIDTH` `MIN_HEIGHT` |
| 自动关闭时长 | `src-win-rate-team-alert-window/App.vue` 的 `AUTO_CLOSE_SECONDS`（当前 45） |
| 弹窗 UI / 配色 / 卡片布局 | 同文件 `<template>` 与 `<style>`；胜率高低的颜色在 `rateColor()` |
| 判定口径（胜率、人数、场次） | `src/shared/shards/ongoing-game/win-rate-team-alert.ts`（纯函数，配单测） |
| 触发时机 / 去重 / 何时收起 | `win-rate-team-alert-controller.ts` 的 `watch()` / `_evaluate()` |
| 展示用的名字与英雄 | 同文件 `_toDisplayPayload()`（主进程补齐，渲染层不查战局） |
| 设置项文案 | `src/shared/i18n/{zh-CN,en}/renderer/settings.yaml`（**中英都要**） |
| 设置项搜索 | `renderer-shared/components/settings-navigation/targets/main-window.ts` **和** `src-main-window/settings-navigation/registry.ts`（两处都要，见 §5） |
| 战绩页宽度 | `PlayerTab.vue` 第 4~5 行的 `@container` 容器 |
| 窗口重绘 / 白框 | `base-akari-window.ts` 的 `_requestRepaint()` `_nudgeResize()` `_probeRenderedContent()` |
| 弹窗强制显示逻辑 | `win-rate-team-alert-window/window.ts` 的 `_reveal()` |

---

## 3. 构建与发布

### 分支策略（重要）

```
custom/wip   日常改动，推送不触发构建
dev          只有确认要出成品时才合并过来，推送即触发构建
```

工作流触发条件：`push` 到 `dev`、`v*` 标签、`workflow_dispatch`。**推 `custom/wip` 不会构建。**

```bash
git checkout custom/wip      # 改这里
# ... 改代码、commit
git push origin custom/wip

# 确认要出成品时：
git checkout dev && git merge --ff-only custom/wip && git push origin dev
```

### 推送认证

仓库配置了 `credential.helper=manager`，直接 push 会因为**两个 Authorization 头**被 GitHub 拒（500）。
在 CI 之外手工推送时这样写：

```bash
TOKEN=$(cat <仓库上一级>/.gh-token.txt.txt | tr -d '\r\n')
B64=$(printf 'x-access-token:%s' "$TOKEN" | base64 -w0)
GIT_CONFIG_COUNT=3 \
GIT_CONFIG_KEY_0=credential.helper GIT_CONFIG_VALUE_0= \
GIT_CONFIG_KEY_1=http.extraheader   GIT_CONFIG_VALUE_1="AUTHORIZATION: basic $B64" \
GIT_CONFIG_KEY_2=http.postBuffer    GIT_CONFIG_VALUE_2=524288000 \
GIT_TERMINAL_PROMPT=0 git push origin dev
```

- 凭据不在仓库里，需要用户重新提供 PAT（`repo` + `workflow` 权限）。
- `git push` 会间歇性 500，**必须写重试循环**，不要一次失败就放弃。

### 构建产物

- 约 7 分钟；`Build Windows` 步骤里 `npm run build` = `tsc` + `vue-tsc` + `electron-vite build`，**类型错误会让整轮失败**。
- Release tag 形如 `ci-<sha>`，产物 `league-akari-win-x64.7z`（约 98 MB）。
- 私有仓库：Windows runner 计费 2 倍，macOS 10 倍（故已删掉 macOS 矩阵，别再加回来）。

### 安装到本机

```powershell
# 1. 必须先把进程杀干净，否则文件占用
Get-Process LeagueAkari -ErrorAction SilentlyContinue | Stop-Process -Force
# 2. 覆盖解压（-aoa 覆盖已有文件；logs 目录不会被删）
& "D:\Program Files\7-Zip\7z.exe" x <7z> -o"<安装目录>" -aoa -y
# 3. 校验
(Get-Item "<安装目录>\LeagueAkari.exe").VersionInfo.FileVersion   # 应为 1.5.2-beta.g<sha>
```

---

## 4. 改完怎么验证

**本地没有 `node_modules`，不要试图装**（约 20 万文件，本机 8.5 文件/秒，实测 2 小时 48 分跑不完）。
所有真实校验在 CI 上做。

### 提交前能做的最低限度

```bash
# 仅语法检查（--noResolve 会屏蔽模块解析错误，只看语法/局部类型）
npx --yes -p typescript@5.6 tsc --noEmit --noResolve --skipLibCheck \
  --target esnext --module esnext --moduleResolution bundler --jsx preserve <文件...>
```

`.vue` 文件要把 `<script setup>` 抽出来单独查（管不了模板）。

### 真正的门禁

推 `dev` → 看 CI 的 `Build package` 步骤。失败时下日志：

```powershell
$jobs = Invoke-RestMethod "https://api.github.com/repos/fengziX/LeagueAkari/actions/runs/<runId>/jobs" -Headers $h
Invoke-WebRequest "https://api.github.com/repos/fengziX/LeagueAkari/actions/jobs/<jobId>/logs" -Headers $h -OutFile log.txt
# 返回的是纯文本（不是 zip），grep "error TS" 即可
```

> **CI 不跑单元测试。** `ci-release.yml` 只执行 `yarn build`（`tsc` + `vue-tsc` + `electron-vite build`），
> 从不执行 `yarn test`。所以本仓库里的 `*.test.ts`（包括 `win-rate-team-alert.test.ts`）
> 目前没有任何自动化在执行 —— 改判定逻辑时不要以为「有单测兜着」。
> 如需补，给 workflow 加一步 `yarn test` 即可，代价是每轮构建多几十秒。

### 运行期验证（读日志）

日志在 `<安装目录>\logs\LA_<时间戳>.log`。关键行：

| 关键字 | 含义 |
| --- | --- |
| `bootstrap: stage=` | 窗口引导进度；停在某一步 = 卡在那一步 |
| `Rendered content probe` | `nodes=` `textLen=` 判断「绘制问题」还是「渲染问题」 |
| `Reveal alert window` | 提醒窗口 show 前后的可见性（白框排查入口） |
| `BrowserWindow show / hide` | 没有 `show` 却有 `hide` = 窗口被「实体化」但没走 show 路径 |
| `Win rate team alert triggered` | 判定命中；后面应紧跟 `showAlert requested` |

---

## 5. 红线与已知坑

### 一定会踩的

1. **新增渲染窗口目录，必须加到 `tsconfig.web.json` 的 `include`**，否则 `vue-tsc` 根本不检查它。
   提醒窗口就因为漏了这一步，把一个编译错误带进了 CI（`969cbc16` 才补上）。
2. **加设置项要同步 7 个地方**，漏一处就静默回落默认值：
   `shared/.../settings.ts`（接口+DEFAULT）→ `main/.../state.ts`（字段+setter）→
   `main/.../index.ts`（register schema + propSync 列表）→ `renderer-shared/.../store.ts`（初始值）→
   `renderer-shared/.../index.ts`（setter）→ `SettingsModal/*.vue`（UI 行）→
   `targets/main-window.ts` + `settings-navigation/registry.ts`（搜索与跳转，**这两处是穷举的**）。
3. **`propSync` 的 key 不能和基类重复**：state 已注册 `focus/ready/status/show/trackedBounds`，
   settings 已注册 `opacity/pinned`。重复会抛 `Prop path ... already registered`。
4. **i18n 的 `renderer/*.yaml` 根级 key 不能重复**，`mergeRendererResources` 会直接抛错。
5. **构建期间不要推 `dev`**：`concurrency.cancel-in-progress: true` 会杀掉正在跑的构建。
   要重跑用 `workflow_dispatch`，不要靠「再推一次」。

### 窗口相关

6. **不要「先 `setBounds()` 再依赖基类 `show()`」**。Windows 上对隐藏窗口 `setBounds` 会把它
   实体化，基类 `show()` 见 `isVisible() === true` 就跳过真正的 show，Electron 不发 `'show'` 事件，
   挂在事件上的重绘永远不执行 → 可见但不出帧的白框。要显示就走 `win.show()` 并主动重绘。
7. 窗口反复 hide/show 是白框高发场景；`repaintResizeNudge: true` 会在显示后 60 ms 做 1px 抖动，
   强制 Windows 重建窗口表面。只给小型浮层窗口开，主窗口不要开（会内容重排）。
8. 新窗口**别装太多 shard**。提醒窗口只装 7 个
   （ipc / app-common / logger / pinia-mobx / setting-utils / setup-in-app-scope / window-manager），
   英雄头像直接走 `akari://league-client/...` 协议，不引资源 provider。

### 平台与 CI

9. `better-sqlite3` 等原生模块只能在 CI 的 `windows-2022` 上重建，本地编译不通。
10. 改了工作流文件后，如果 Actions 没反应，检查**默认分支是否还有该工作流**（GitHub 只在默认分支索引）。
11. fork 的 `push` 触发依赖仓库已在 Actions 页面启用；未启用时用 `workflow_dispatch`。

### 产品红线

12. **不要启用/触发应用内的自动更新**。成品指向官方仓库，点一次就把自定义功能覆盖掉。

---

## 6. 未完成与风险

| 项 | 状态 |
| --- | --- |
| 白框修复 | 三轮修复中，「1px 抖动」属经验性兜底；若复现，按 §4 的 `Reveal alert window` 日志再收紧 |
| `start-akari.bat` | 本地 yarn 构建时期的遗物，已无用途，可删（仍在版本控制中） |
| `.yarn/cache` 806 MB | 已被 `.git/info/exclude` 排除，不影响仓库；本地可删 |
| `.gitattributes` | 工作区有一处未提交的行尾规则改动，与功能无关 |
| 本地依赖 | 没有 `node_modules`；任何「本地跑一下」的验证都不可行，只能靠 CI |

---

## 7. 合并上游

```bash
git fetch upstream
git checkout custom/wip
git merge upstream/dev        # 冲突热点见下
```

历史冲突热点（2026-11-30 那次，24 提交 / 300 文件）：

- `window-manager/{index,lifecycle-controller}.ts` —— 窗口列表改名（aux/opgg → secondary）
- `renderer-shared/shards/window-manager/{context,index,store,windows}.ts` —— 命名空间常量改名
- `settings-navigation/registry.ts` —— 上游把注册表搬到了 `renderer-shared/.../targets/`
- `PlayerTab.vue` —— 上游调整了响应式布局，注意别把「无宽度上限」的改动丢掉

合并后**必须重新核对**：`base-akari-window.ts` 是否被上游改动（我们的白框修复都在里面）、
4 条胜率队设置项是否还挂在新的 targets 文件里。
