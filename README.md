# Kurot Atlas

Kurot Atlas 是面向游戏开发的桌面资源编辑器，支持序列帧动画（MovieClip）和位图字体（BitmapFont）。

## 下载与安装

适用于 Apple Silicon Mac，最低系统版本为 macOS 14.5。

在 [Releases](https://github.com/kurot-engine/kurot-atlas-release/releases) 中选择版本，下载名称以 `-mac-arm64.dmg` 结尾的安装包。打开镜像，将 Kurot Atlas 拖入「应用程序」。请从「应用程序」启动，以便后续安装更新。

如需验证下载，请将同版本的 `SHA256SUMS` 与安装包放在同一目录，在该目录运行以下命令，只校验 DMG。

```sh
grep -E '[.]dmg$' SHA256SUMS | shasum -a 256 -c -
```

## 应用内更新

从 0.1.1 开始，应用会自动检查更新。点击状态栏的新版本提示，或选择「Kurot Atlas → 检查更新…」，即可查看说明、下载并重启安装。下载期间可以继续编辑。

**0.1.0 用户**需要先手动安装一次新版 DMG，替换旧版应用。Release 中的 `.app.tar.gz`、`.sig` 和 `latest.json` 供应用内更新使用，无需手动下载。

## 开始使用

- **序列帧动画** · 按 ⌘N 从 PNG 序列创建动画，编辑时间轴、复用素材、设置动作中心或使用多参考帧对齐。导出 MovieClip JSON 和 PNG。
- **位图字体** · 从散图新建或从整张 PNG 切字，预览样文，批量换图、对齐、设置数字等宽和调整字偶间距。导出 Kurot BitmapFont v1 的 `.fnt` 和 PNG。
- **优化图集** · 在图集视图对比排布、纹理面积和 PNG 大小。支持紧凑尺寸、4 像素对齐、2 的幂和保留排布。可自动选择无损索引色或 RGBA，也可仅压缩 PNG 并保持坐标不变。
- **已有资源** · 按 ⌘O 打开 Atlas 工程、动画或字体成品。0.2.0 起支持只读导入已验证的 TextureMerger v2 字体工程（`.tmf`）。

按 ⌘S 保存可继续编辑的 `.katlas` 工程，按 ⌘E 导出游戏资源。使用旧客户端时，请先确认字体加载器支持 Kurot BitmapFont v1。

本仓库用于分发安装包和版本说明。GitHub 自动生成的 Source code 压缩包只包含本仓库的分发文档。
