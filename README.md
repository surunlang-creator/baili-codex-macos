# 白璃流光 · Codex for macOS

给 macOS 上的 Codex 加入开场动画、动态壁纸、本地音乐和互动桌宠。开场与工作背景可独立选择，输入框和窗口外观也能单独调整。

**[下载 v1.3.14 · Apple 芯片 Mac（约 170 MiB）](https://github.com/surunlang-creator/baili-codex-macos/releases/download/1.3.14/Codex-Baili-Glow-1.3.14-arm64.zip)**

[版本说明](https://github.com/surunlang-creator/baili-codex-macos/releases/tag/1.3.14) · [历史版本](https://github.com/surunlang-creator/baili-codex-macos/releases)

也可以在终端下载并校验安装包。

```sh
npx baili-codex-macos@1.3.14
```

## 演示

![白璃流光动态背景和界面演示](baili-demo.gif)

![Toward the Dawn 宣传动画](docs/toward-the-dawn.gif)

## v1.3.14 更新

输入框调低不透明度时，滚到输入框后方的聊天文本会被遮住，壁纸仍然可见。纯白底仅应用于输入框，切回壁纸模式会恢复之前的不透明度。

## 安装与启动

1. 准备一台 **Apple 芯片 Mac**，安装 **Node.js 22.3 或更高版本**和官方 ChatGPT/Codex 客户端。启动器默认从 `/Applications/ChatGPT.app` 查找客户端。
2. 下载并解压上方安装包，把 **Codex · 白璃流光.app** 拖入「应用程序」。
3. 保存当前工作，按 **⌘Q** 完全退出官方客户端，再双击 **Codex · 白璃流光**，进入完整模式。

如果官方客户端已经运行，点击白璃会将已有窗口带到前台。需要加载完整流光界面时，请按第 3 步重新启动。

## 功能与入口

| 功能 | 入口与用法 |
| --- | --- |
| 开场动画 | 在菜单栏月亮的「下次开场动画」或「素材库 → 开场动画」中选择。内置白璃和淡紫龙娘，也能导入 MP4、MOV、M4V。素材卡片展示视频封面。 |
| 动态壁纸 | 在「素材库」选择图片或视频。工作背景会记住上次的选择，可以和开场动画分别设置。 |
| 本地素材管理 | 开场动画卡片支持右键将自定义视频移到废纸篓，内置动画受删除保护。 |
| 输入框背景 | 「白璃设置 → 输入框背景」支持纯白和壁纸两种模式。壁纸模式可拖动不透明度，输入框只透出壁纸，滚到后方的消息文字会被遮住。消息区保留动态壁纸。 |
| 界面外观 | **Control + Option + B** 打开白璃设置。可调背景强度、明暗、左侧菜单和右侧浏览器透明度。设置与素材库提供暗夜玻璃和暖白雾紫两套风格。 |
| 本地音乐 | 在素材库添加本地曲目。支持拖动进度、调音量、顺序播放、单曲循环与随机播放。开启背景视频声音时，会暂停音乐播放器。 |
| 流光与萌宠 | **Control + Option + G** 打开流光设置。可调整输入框流光，选择一只或多只桌宠。 |

工作背景视频默认静音。普通 MP4/MOV 可使用无音轨播放副本，实际可播放的编码取决于客户端。

## 使用与数据

白璃流光是非官方外观启动器，保留官方 App 文件。安装包采用本地临时签名，尚未经过 Apple 公证。

完整模式会为已登录的客户端开启本机调试端口，同一台 Mac 上的其他程序可能通过该端口访问客户端。要关闭端口，请按 **⌘Q** 完全退出官方客户端。

导入工作素材库的图片、视频和音乐保存在本机 IndexedDB。清理客户端数据目录可能导致素材丢失。无音轨副本用于静音播放，文件中仍可能保留原始音频字节。AirPods 自动切换行为尚未经过实机验证。

## 来源与许可

白璃动画基于 [chenyi380/baili-codex](https://github.com/chenyi380/baili-codex)。淡紫龙娘开场与循环素材来自 [wynneceles/ai-boot-animations](https://github.com/wynneceles/ai-boot-animations/tree/main/codex)，其作者享有权利的部分采用 [CC BY-NC-ND 4.0](https://creativecommons.org/licenses/by-nc-nd/4.0/deed.zh-hans) 许可。输入框流光基于 [yicun0316/dsh-claude-slider](https://github.com/yicun0316/dsh-claude-slider)。

各部分代码、动画、音乐和角色素材适用各自的许可与署名要求。详见 [LICENSE](LICENSE)、[ASSET-NOTICE.md](ASSET-NOTICE.md)、[NOTICE.md](NOTICE.md) 及 App 内附的第三方声明。
