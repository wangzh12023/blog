---
title: "yt-dlp 失效时：从 media-internals 定位真实视频地址"
date: 2026-11-28
tags: ["yt-dlp", "Chrome", "video", "debugging"]
---

`yt-dlp` 无法直接识别网页时，可以沿着“网页 → 播放器页面 → 真实媒体地址”的链路逐层排查。

<!--more-->

> 仅保存自己有权下载的内容。本文不讨论 DRM 解密。

## 先判断是哪一种失败

先运行：

```bash
yt-dlp --verbose "网页 URL"
```

常见情况分为两类：

1. 输出明确提到 `KnownPiracy`、`KnownDRM`，或提示网站被认定为 piracy、DRM：命中了 `unsupported.py` 中的本地规则。
2. 只有普通的 `Unsupported URL`：通常只是没有专用 extractor，通用解析器也没能从页面中找到媒体。

这两种情况不能混为一谈。本次遇到的是第二种，并不是域名被加入了拒绝名单。

## `unsupported.py` 是什么

`yt_dlp/extractor/unsupported.py` 是 `yt-dlp` 包内的本地代码，不会把 URL 上传到官方服务器判断。当前版本主要包含：

- `KnownDRMIE`：已知所有视频均使用 DRM 的网站。
- `KnownPiracyIE`：项目明确不再支持的盗版网站。
- `KnownLiabilityIE`：项目认为继续支持会带来责任风险的网站。

可以先定位文件：

```bash
# Homebrew 安装
find "$(brew --prefix yt-dlp)" -path "*/yt_dlp/extractor/unsupported.py"

# pip 安装，并且当前 Python 可以导入 yt_dlp
python3 -c 'import inspect, yt_dlp.extractor.unsupported; print(inspect.getsourcefile(yt_dlp.extractor.unsupported))'
```

如果确认是非 DRM 内容，只是域名误命中了本地规则，可以在 `KnownPiracyIE.URLS` 或 `KnownLiabilityIE.URLS` 中找到对应正则并删除或注释，然后重新运行 `yt-dlp`。

注意：

- 不要通过修改 `KnownDRMIE` 尝试绕过 DRM。
- 修改安装目录会在 `yt-dlp` 更新后被覆盖。
- 删除规则只是不再提前拒绝，后续仍可能得到普通的 `Unsupported URL`。
- 如果网站没有专用 extractor，仍需继续寻找真实媒体地址。

## 通过 Chrome 找到播放器页面

1. 在 Chrome 打开 `chrome://media-internals/`。
2. 点击左下角 **Clear Players**。
3. 回到目标网页，刷新并播放视频 5～10 秒。
4. 返回 `media-internals`，搜索目标网站域名。
5. 选择最新的 `kPlay` 或 `kSuspended` 项，不选 `Destroyed`。
6. 在右侧找到并复制完整的 `kFrameUrl`。

不要复制左侧的 `blob:https://...`。`blob:` 通常只是当前页面内的临时对象地址，不能直接交给命令行下载。

`media-internals` 本身不是下载器。它在这里的作用是帮助找到真正承载播放器的 iframe 页面。

## 尝试解析 `kFrameUrl`

```bash
yt-dlp \
  --cookies-from-browser chrome \
  --impersonate chrome \
  --referer "原网页 URL" \
  "kFrameUrl"
```

如果仍然提示 `Unsupported URL`，先保存播放器页面：

```bash
yt-dlp \
  --cookies-from-browser chrome \
  --impersonate chrome \
  --write-pages \
  --skip-download \
  "kFrameUrl"
```

在保存的页面和 JavaScript 中搜索：

```text
data-config
sources
file
.m3u8
.mp4
main.js
```

常见情况包括：

- 媒体地址直接写在 HTML 或 JavaScript 中。
- `sources` 经过 Base64 编码。
- `data-config` 被站点脚本加密，需要分析对应的解密函数。
- 地址带有短期有效的签名参数，需要立即使用。

配置加密通常是网站特定逻辑，不存在适用于所有网站的一条通用解密命令。

## 下载真实媒体地址

### HLS / M3U8

先查看可用画质：

```bash
yt-dlp -F "真实 master.m3u8 URL"
```

选择画质并下载：

```bash
yt-dlp \
  --concurrent-fragments 8 \
  -f "画质 ID" \
  --merge-output-format mp4 \
  -o "视频名称.%(ext)s" \
  "真实 master.m3u8 URL"
```

### 直接 MP4

```bash
yt-dlp --continue -o "视频名称.%(ext)s" "真实 MP4 URL"
```

如果服务器要求浏览器上下文，可以补充：

```text
--cookies-from-browser chrome
--impersonate chrome
--referer "播放器页面 URL"
--add-header "Origin:https://播放器域名"
```

## 网络问题

解析成功但下载失败时，常见原因有：

- Cookie、Referer 或 Origin 缺失。
- 签名 URL 已过期。
- 当前 IP 与生成签名时的 IP 不一致。
- 地区限制。
- DNS 把 CDN 域名解析到了错误节点。
- 单连接限速或 CDN 分片连接不稳定。

HLS 可以使用 `--concurrent-fragments`。普通 MP4 可以先检查服务器是否支持 Range：

```bash
curl -I -H "Range: bytes=0-1023" "真实 MP4 URL"
```

返回 `206 Partial Content` 说明可以进行分段续传或并行下载；返回 `200` 则通常不适合这样处理。

## 下载后校验

查看分辨率、编码、时长和大小：

```bash
ffprobe -v error \
  -show_entries format=duration,size \
  -show_entries stream=codec_name,width,height \
  -of json "视频.mp4"
```

扫描整个文件是否存在媒体错误：

```bash
ffmpeg -v error -i "视频.mp4" -map 0 -c copy -f null -
```

命令没有输出错误，通常说明文件结构和媒体流完整。

## 最短记忆清单

1. 先用 `yt-dlp --verbose` 区分“本地拒绝规则”和“普通不支持”。
2. 命中 `unsupported.py` 时，先确认类别和是否确实为非 DRM 内容。
3. 普通不支持时，通过 `chrome://media-internals/` 找到 `kFrameUrl`。
4. 从播放器页面的 `data-config` 或 `sources` 中取得真实 `.m3u8` / `.mp4`。
5. 使用 `yt-dlp` 下载，并补齐 Cookie、Referer、Origin 等请求信息。
6. 遇到 CDN 问题时检查 DNS、地区、签名有效期和 Range 支持。
7. 最后使用 `ffprobe` 和 `ffmpeg` 校验。

