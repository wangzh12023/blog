---
title: "关闭 Clash TUN 后使用 Antigravity 桌面版与 CLI"
date: 2026-11-30
tags: ["Antigravity", "Clash", "proxy", "macOS", "configuration"]
---

在 macOS 上同时使用 Clash 和企业内网 VPN（如 aTrust）时，开启 Clash 的 TUN 虚拟网卡容易与 VPN 抢占系统路由和 DNS。其实不必依赖全局 TUN 接管流量，只要保留 Clash 的本地混合代理端口，再分别打通 CLI 与 Electron 桌面端的代理入口并配置内网绕过，就能让两者稳定共存。

<!--more-->

## 问题场景与进程分层

当需要兼容同样创建 `utun` 虚拟网卡的企业内网 VPN 时，最直接的冲突来源就是 Clash 的 TUN 模式。把 TUN 关掉后，Clash 只在本地监听混合端口（例如默认的 `127.0.0.1:7897`，同时支持 HTTP/HTTPS 与 SOCKS5），不再插手系统全局路由，也就不会和 VPN 抢路由表。

但关闭 TUN 之后，类似 Antigravity 这样的 AI 开发工具往往会断连，核心原因在于客户端进程分为两层，走代理的机制并不相同：

- **CLI 与后台语言服务**：终端里的 `agy` CLI 和桌面版底层的 `language_server` 都是独立的原生可执行文件。在没有系统全局接管或关闭系统代理时，它们依赖标准的 `HTTP_PROXY` / `HTTPS_PROXY` 环境变量确定出口。
- **Electron 桌面前端**：`Antigravity.app` 本身是 Electron 应用，界面层和扩展宿主运行在 Chromium 网络栈上，除了需要后端进程继承环境变量外，前端还需要通过启动参数显式传入 `--proxy-server` 与 `--proxy-bypass-list`，才能统一代理出口并保证内网域名直连。

客户端本身已支持代理，实际只需把端口检查、环境变量、Electron 启动参数和内网绕过规则整理成固定的启动入口。

## 解决思路与对接步骤

### 1. 代理客户端侧：保留本地端口并设置绕过规则

在 Clash Verge 中关闭 TUN 模式（`enable_tun_mode: false`），保留混合端口 `7897` 监听。

同时在系统代理绕过列表（`system_proxy_bypass`）中加入回环地址（`127.0.0.1`、`localhost`、`<local>`）、`*.local`、私有网段（`10.0.0.0/8`、`172.16.0.0/12`、`192.168.0.0/16`）以及内网域名后缀，确保日常浏览器和系统层请求能够准确分流。

### 2. CLI 侧：用独立包装脚本替代 Shell 函数

不建议直接修改官方 CLI 二进制，也不建议只依赖 `~/.zshrc` 里的 shell 函数注入环境变量——shell 函数只在交互式终端中生效，脚本调度、非交互子进程或外部工具调用时很容易失效。

更稳妥的做法是在 `PATH` 目录（如 `~/.local/bin/agy-proxy`）放一个轻量的独立可执行脚本，按三步对接官方 `agy`：

1. **端口预检**：启动前先探测 `127.0.0.1:7897` 是否处于监听状态，代理客户端没开时直接报错退出，避免客户端静默卡在连接超时上。
2. **注入代理环境变量**：导出 `HTTP_PROXY`、`HTTPS_PROXY`（及对应小写变量）指向 `http://127.0.0.1:7897`，并设置逗号分隔的 `NO_PROXY` / `no_proxy` 列表，把回环地址、私有网段、`.local` 与需要直连的内网域名加进去。
3. **透传参数**：终端直接调用包装命令时，将所有参数原样 `exec` 交给官方 `agy` 可执行文件。

### 3. 桌面端：处理 Electron 双层参数与 macOS 单实例行为

桌面端可以在同一个包装脚本中增加一个桌面启动分支（如 `--desktop`），再用 macOS AppleScript 封装成一个独立的 `.app` 启动器（如 `Antigravity Proxy.app`），方便从 Spotlight 或 Dock 启动，并在前置检查失败时弹出系统提示框。

macOS 上拉起 Electron 桌面版需要额外处理两个细节：

1. **同时覆盖环境变量与 Chromium 启动参数**：通过 `open -a /Applications/Antigravity.app --env ... --args ...` 启动时，用 `--env` 注入 `HTTP_PROXY`、`HTTPS_PROXY` 和 `NO_PROXY`（供主进程和 `language_server` 后台继承），同时用 `--args` 传入 `--proxy-server=http://127.0.0.1:7897` 和 `--proxy-bypass-list=...` 控制 Chromium 前端。需要特别留意格式差异：`NO_PROXY` 用**逗号**分隔，而 Chromium 的 `--proxy-bypass-list` 必须用**分号**分隔，本地直连需写为 `<local>`，泛域名需显式写出 `*.example.com` 形式。
2. **拦截未带代理启动的旧单实例**：macOS 的 Electron 应用默认按单实例运行。如果之前直接打开过无代理的官方应用，后续再带 `--env` 和 `--args` 执行 `open -a` 只会把旧进程切到前台，新参数会被静默忽略。因此启动脚本应先检查目标主进程是否已在运行、命令行中是否已带有目标 `--proxy-server` 参数；已带代理则直接唤起，未带代理则报错提示先按 `⌘Q` 完全退出后再重启。

## 效果验证与使用边界

整套入口配置好后，可以用两条常规命令直接验证流量链路：

- 用 `lsof -nP -iTCP:7897` 检查端口连接，确认桌面端主进程和 CLI 进程均建立了连向本地 `7897` 端口的 `ESTABLISHED` 连接。
- 用 `ps eww` 查看桌面端主进程的启动命令行和环境变量，确认 `--proxy-server`、`--proxy-bypass-list` 与 `HTTP_PROXY` 均已落到运行中的进程上。

如果平时仍需要浏览器和其他桌面软件走分流，保持 Clash 的“关闭 TUN + 开启系统代理”是最省心的日常状态；若要在彻底关闭系统代理的情况下长期与企业 VPN 并存，建议在对应环境下单独验证一遍断网与内网域名直连情况。
