# Kurot Atlas

Kurot Atlas 是面向游戏开发的序列帧动画编辑器，支持素材复用、时间轴编辑、多参考帧对齐和 MovieClip 图集导出。

## 下载与安装

适用于 Apple Silicon Mac，最低系统版本为 macOS 14.5。

在 [Releases](https://github.com/kurot-engine/kurot-atlas-release/releases) 中选择版本，下载名称以 `-mac-arm64.dmg` 结尾的安装包。打开镜像，将 Kurot Atlas 拖入「应用程序」。升级时可以用新版替换旧版应用。

如需验证下载，请将同版本的 `SHA256SUMS` 与安装包放在同一目录，在该目录运行 `shasum -a 256 -c SHA256SUMS`。

## 开始使用

按 ⌘N 从 PNG 序列创建动画，或按 ⌘O 打开工程或已有 MovieClip。按 ⌘S 保存可继续编辑的工程，按 ⌘E 导出游戏使用的 JSON 和 PNG。

本仓库用于分发安装包和版本说明。GitHub 自动生成的 Source code 压缩包只包含本仓库的分发文档。
