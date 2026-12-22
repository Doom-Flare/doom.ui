# doom.ui · 地图界面与倒计时

在快捷栏上方显示任务进度、在回合结束前倒计时，或用屏幕顶部的进度条表示剩余目标。地图作者通过函数指定显示内容、接收玩家和持续时间。

**需要 [doom.schedule v2 或更高版本](https://github.com/Doom-Flare/doom.schedule)**。提示、闪烁和动作栏淡出会调用调度器。缺少依赖时，文字可能正常出现，后续效果却没有执行。

[English](README.en.md) · [许可条款](LICENSE)

## 下载与安装

| Minecraft Java 版 | 下载文件 |
|---|---|
| 1.21.6–1.21.8 | [doom.ui-v2.1.1-mc1.21.6-1.21.8.zip](dist/doom.ui-v2.1.1-mc1.21.6-1.21.8.zip) |
| 1.21.9–1.21.10 | [doom.ui-v2.1.1.zip](dist/doom.ui-v2.1.1.zip) |
| 1.21.11–26.3 | [doom.ui-v2.1.1-mc1.21.11+.zip](dist/doom.ui-v2.1.1-mc1.21.11+.zip) |

选一份与游戏版本匹配的压缩包。可用 [SHA256SUMS.txt](dist/SHA256SUMS.txt) 核对下载文件。

1. 解压后，找到直接包含 `pack.mcmeta` 的目录。若目录名带版本后缀，可改为 `doom.ui`。将它放到存档的 `datapacks/` 下。服务器使用实际世界目录。
2. 检查 目录层级，例如 `datapacks/doom.ui/pack.mcmeta`。若有两层同名目录，保留含有 `pack.mcmeta` 的那一层。
3. 执行 `/reload`，再用 `/datapack list enabled` 确认已启用。

## 给自己显示一条任务提示

以玩家身份在聊天栏执行，观察快捷栏上方的金色文字。

```mcfunction
/function doom.ui:api/actionbar {with:{targets:"@s",content:[{text:"已找到 2 / 3 把钥匙",color:"gold"}],time:200}}
```

`@s` 指当前执行者。要向所有在线玩家广播，可改用 `@a`。从服务端控制台调用时请明确指定玩家。把示例放进 `.mcfunction` 文件时，去掉行首的斜杠。

## 多条提示同时显示时

加载时会将命令链长度上限设为 `2147483647`。若地图限制了每刻命令数，请在安装前记录原值，重载后核对。

每名玩家最多有 10 个动作栏槽位、20 个倒计时槽位。倒计时超过上限时，新请求可能留下无法自动清除的显示片段。重复触发同一目标前，先检查上一轮是否已经结束。

Bossbar 只接受 `pink`、`blue`、`red`、`green`、`yellow`、`purple` 和 `white`。示例中的文本颜色 `gold` 不能直接用作 Bossbar 颜色。

多人地图建议按实际在线人数测试倒计时。历史压测结果和已知问题见[更新记录](CHANGELOG.md)。卸载时先执行 `/function doom.ui:__unload__`，再移除目录并重载。


## 参考资料

- [安装](docs/01-安装.md)
- [用法与API](docs/02-用法与API.md)
- [示例调用串](docs/03-示例调用串.md)
- [兼容与版本](docs/04-兼容与版本.md)
- [致谢与许可](docs/05-致谢与许可.md)
- [更新记录](CHANGELOG.md)
