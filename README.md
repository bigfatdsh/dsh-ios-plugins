# DSH 手机端插件包（iOS）

这台 iPhone 上正在跑的 **10 个** DSH 插件，按 dsh-ios + DSH `0.2.2-rc.4` 适配后打包，用于换机 / 重装后恢复。

快照：DSH iOS App · 引擎 `0.2.2-rc.4` · profile `web` · Node `v24.20.0` · 2026-12-05。

## 包里有什么

| 插件 | 版本 | 作用 |
|---|---|---|
| `dsh-mobile-ios` | 1.0.0 | 手机网页适配层：安全区、抽屉、键盘、弹窗、触控目标、小鲸鱼定位 |
| `dsh-cookie-guard` | 1.0.0 | 清理登录 Cookie 累积，防请求头超 16KB 后 Web UI 打不开 |
| `dsh-session-cost` | 1.1.0 | 本轮 / 本会话花费投影（DeepSeek 峰谷价目），给 mobile-ios HUD 供数 |
| `dsh-exec-optimizer` | 1.1.0 | 并行、重试、结果截断、JSON 压缩、cacheSafe、防复读 |
| `dsh-tool-token-optimizer` | 1.1.0 | 工具结果落盘前压缩；超预算留头尾 + 报错行 + 精确取回路径 |
| `@alanzhao/dsh-memory-lite` | 0.4.1-adapted.1 | 跨会话 Markdown 记忆 + 5 个记忆工具 |
| `dsh-plugin-fast` | 1.0.0 | 一次调用装插件 + `plugin_doctor` 体检 |
| `dsh-wpac` | 0.9.0 | WPAC 预设 + `wpac` 技能 |
| `dsh-context` | 0.82.1 | 上下文洞察：`/context` 命令、上下文投影 |
| `dsh-whale-widget` | 0.4.2 | 网页版余额小鲸鱼：余额、今日已用、消耗与菜单 |

合计 10 个插件、284 个文件、约 9.6 MB。另有 `profile/`：

- `cordis.patch.yml`：记忆 80 回合 / 45 分钟、工具结果 1,600 字符等覆盖
- `exec-optimizer.json`：`resultCap:false`，结果大小交给 tool-token-optimizer

## 相比 2026-11-15 那版

- 去掉 `dsh-univer-turbo`：本机没有 `dsh-univer-office`，它没有工具可包
- 新增 `dsh-exec-optimizer`、`dsh-tool-token-optimizer`、`dsh-memory-lite`、
  `dsh-plugin-fast`、`dsh-context`、`dsh-whale-widget`
- `dsh-mobile-ios` 加入本地修复：刘海 / Home 条安全区、侧栏遮罩点击、
  exec 面板与通用浮层 clamp、小鲸鱼固定在输入框上方
- `dsh-plugin-fast` 修了 iOS 宿主路径与内置包误报
- `dsh-wpac` 工具面按 rc.4 的 `standard` 重新同步（123 行）

## 怎么装

**1. 放插件**

```bash
mkdir -p ~/.dsh/profiles/web/vendor
tar -xzf plugins.tar.gz -C ~/.dsh/profiles/web/vendor/
```

压缩包解开就是 10 个插件目录。

**2. 加依赖与 bundle**

在 `~/.dsh/profiles/web/package.json` 的 `dependencies` 里为每个目录加：

```json
"dsh-mobile-ios": "link:vendor/dsh-mobile-ios"
```

其余同理（`@alanzhao/dsh-memory-lite` 用 `link:vendor/dsh-memory-lite`），
再把 `dsh.profile.bundles` 设为 `MANIFEST.json` 里的 `bundles` 顺序。

`dsh-context` 是 npm 包，依赖 `zod`；优先在 App 的插件页
（或插件管理器）安装 `dsh-context@0.82.1`，它会自己补依赖；
手动恢复时记得在 profile 里补 `zod@4.4.3`。

**3. 应用 profile 覆盖**

不要整文件覆盖已有的 `cordis.patch.yml`；把 `profile/cordis.patch.yml` 里
`memory-lite`、`tool-token-optimizer` 两段合并进去，删掉失效的 `plugin-market`。
`profile/exec-optimizer.json` 可直接放到 `~/.dsh/`（没有才复制）。

**4. 重启**

bundle 只在启动时装载；重启 App / 引擎后生效。

## 说明

- `dsh-mobile-ios`、`dsh-session-cost`、`dsh-context`、`dsh-whale-widget` 的 UI
  只在**网页版**显示；原生 SwiftUI 界面不跑插件浏览器代码，只显示工具与命令结果。
- 没装 `dsh-pet`、`dsh-pet-bibo-voice`：79 MB 网页桌宠，原生不渲染，还会周期性调模型。
- 没装 `dsh-univer-office` / `dsh-univer-turbo`：`libsql` 与 Rust binding 在 iOS 加载不了。
- `dsh-wpac` 自带的 `corpus/自由之人/` 是作者原创小说素材，仅随插件打包。
