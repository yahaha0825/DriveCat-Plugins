# Yahaha 的 DriveCat 插件源

在 DriveCat 的「插件管理 → 插件市场 → 管理源」里添加以下地址，名称可填 `Yahaha 源`。

```text
https://yahaha0825.github.io/DriveCat-Plugins
```

备用源为 `https://raw.githubusercontent.com/yahaha0825/DriveCat-Plugins/main`。两个地址指向同一套文件，任选其一。无需在末尾追加 index.json。

## 网盘智能整理 0.1.0 · 测试版

适用于已连接 115 网盘并支持 drive.move 的 DriveCat。选择具体子目录，先扫描预览，再逐组核对。只检查散装视频和直接下级的可识别番号目录，不扫描整盘。

- 规范 MP4、MKV 文件名，移除 @ 前缀，将番号转为大写并归入同名目录。按原名保留版本标记，无标记时不补后缀。
- 支持 ABC-001、ABC-001-C、ABC-001-LTX、ABC-001-LTX-C。只识别名称，不检测视频内容。
- 同版本重名、疑似分段、多正片、字幕、未知附件及版本冲突留待人工复核。
- 默认将疑似广告移入所选目录下的 `_LTX隔离`。直接删除需要额外确认，可能无法恢复。首次使用建议选一个只放测试副本的小目录，先试隔离。
- 预览单 10 分钟内一次有效，执行前会复查。处理失败会停止，已完成的操作不会自动撤销。操作记录仅在本次页面会话中保留。

## 权限及验证

通过宿主获取网盘列表和目录，使用网盘重命名、移动、建目录（drive.upload）及删除权限。无需单独提供网盘凭证。社区包未签名，尚未完成真实 DriveCat 和 115 联调。

[源索引](index.json) · [插件包（含完整源码）](smart-organizer-0.1.0.zip) · [DriveCat 官方插件开发说明](https://github.com/Bespertrijun/drivecat-official-plugins)

