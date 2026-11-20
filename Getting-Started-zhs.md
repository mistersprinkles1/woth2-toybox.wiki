[English](Getting-Started) · [Deutsch](Getting-Started-de) · [Español (España)](Getting-Started-es) · [Español (Latinoamérica)](Getting-Started-la) · [Français](Getting-Started-fr) · [Italiano](Getting-Started-it) · [Polski](Getting-Started-pl) · [Português (Brasil)](Primeiros-Passos) · [Русский](Getting-Started-ru) · [日本語](Getting-Started-ja) · **简体中文** · [繁體中文](Getting-Started-zht)

# 新手入门

## 下载

从 [Releases 页面](https://github.com/mistersprinkles1/woth2-toybox/releases/latest)下载最新的 **WOTH2-Toybox-<version>-windows-x86_64.zip**。大约 160 MB，免费。支持 Windows 10 和 11。Linux 上，在同一个页面下载 **WOTH2-Toybox-<version>-linux-x86_64.tar.gz**。

没有电脑，或者在主机上玩？用网站：[woth2toybox.com](https://woth2toybox.com)。见 [网站和主机](Website-and-Consoles-zhs)。

## 安装

1. 右键点击 zip › **全部解压缩**。
2. 打开文件夹，双击 **WOTH2 Toybox**。
3. 会弹出一张卡片问 **安装 Toybox？**
   - **安装** 会把它放进开始菜单和桌面，和别的程序一样。只要几秒钟，然后 Toybox 会重新打开。之后你可以删掉下载的那个文件夹。
   - **暂不** 这次从文件夹里运行，下次再问。
   - **留在这里** 从文件夹里运行，以后不再问。

随时可以在 **Windows 设置 › 应用 › 已安装的应用** 里卸载。不管怎样，你的备注和设置都会留着。

开着 Windows 11 的智能应用控制也能运行。zip 里的程序只有官方的 Godot 和 Node.js 文件，都有它们开发者的签名。其他都是普通文件。

**Linux：** 解压文件，运行 **WOTH2 Toybox**。没有安装卡片。它直接在你解压出来的文件夹里运行。

## 第一次启动

**1. 提示。** 一个大提示会告诉你 Toybox 是非官方的粉丝自制工具。点击 **我明白了**。每次启动都会显示，直到你勾选 **不再显示**。可以用 **设置 › 再次显示提示** 把它找回来。提示上的 **加入 DISCORD** 会在浏览器中打开 Toybox 的 Discord。提示不会关掉。

![启动提示](images/notice.png)

**2. 找到你的存档。** Toybox 会自己找到你的 Way of the Hunter 2 存档，位置在：

```
%LOCALAPPDATA%\WOTH2\Saved\SaveGames\Account_<number>\SaveData.nrgs
```

如果这台电脑上有不止一个 Steam 账号在玩，它会用当前登录 Steam 的那个账号的存档。

如果找不到存档，会显示 **没找到存档文件** 和三个按钮：
- **选择我的存档文件…** 从别的地方选一个存档（.nrgs 或 .bak）。
- **我在主机上玩** 不用存档：完整地图、所有兽群和需求点、你的备注和百科。
- **重试** 再找一次。

**3. 找到游戏。** Toybox 从游戏自己的文件里读取地图和百科，所以它会在你的 Steam 库里找游戏。找不到的话会显示 **游戏在哪里？** 点击 **找游戏文件夹**，选名叫“Way of the Hunter 2”的文件夹。想知道它在哪：在 Steam 里右键点击游戏 › 管理 › 浏览本地文件。

**4. 第一次打开每张地图。** 第一次打开一张地图时，会显示 *第一次打开新劳伦西亚：正在读取游戏文件* 和一个进度条。这只会有一次。游戏更新后可能会再来一次。

**5. 只出现一次的卡片。** 你可能会看到一张介绍更新内容的卡片，还有一张叫 **帮助改进战利品评分** 的卡片，问你要不要分享你的击杀。见 [设置](Settings-zhs#帮助改进战利品评分)。

## 界面

每个页面上都有顶栏：

| 按钮 | 作用 |
|---|---|
| **地图** | 狩猎地图。见 [地图](Map-zhs)。 |
| **统计** | 用数字和图表看你的狩猎日志。见 [统计](Stats-zhs)。 |
| **百科** | 游戏的百科，加上战利品、兽群等是怎么算的。见 [百科](Encyclopedia-zhs)。 |
| **存档** | 备份和存档副本。见 [存档](Saves-zhs)。 |
| **挑战** | 每日和每周挑战，还有你的奖励。见 [挑战](Challenges-zhs)。 |
| **排行榜** | 和其他 Toybox 猎人比比狩猎成绩。见 [排行榜](Leaderboard-zhs)。 |
| **设置** | 所有选项。见 [设置](Settings-zhs)。 |
| **刷新** | 重新读取存档（F5）。游戏运行时也可以放心用。 |
| **更新内容 · v1.3.1** | 每个版本改了什么。数字是你现在用的版本。 |
| **游戏内模组** | Toybox Stats，把你的狩猎手记放进游戏里的模组：下载它，看看怎么装，Windows 和 Steam Deck / Linux 都有。 |
| **Wiki** | 打开这个 wiki。 |
| **Discord** | 在浏览器中打开 Toybox 的 Discord。 |
| **反馈** | 发送问题报告、纠正、建议或意见。 |
| **?** | 键盘和鼠标（F1）。 |
| **☕**（最右边的小杯子） | 支持 Toybox。它不会解锁或买到任何东西。 |

游戏运行时，顶栏会用红字显示 **游戏正在运行 · 只能查看**。一切照常能用。只有「存档」页面上的 加载、导入存档 和 从头开始 要等游戏关掉。

## 跟上游戏

游戏保存时，Toybox 会发现新存档并自己读取（*游戏已保存。正在显示新存档。*）。你可以在第二个屏幕上开着 Toybox 玩。如果你想自己点，把 **设置 › 新存档** 设成 **我点「刷新」**：有新存档时 刷新 按钮会变成金色。

游戏只在保存时才写入存档，所以新的猎获要等你在游戏里下次保存后才会出现。

## 更新

有新版本时，会弹出一张卡片：**新版本：X**：
- **立即更新** 下载它（约 160 MB），装好后重新打开 Toybox。你的备注、设置和存档都会留着。
- **以后** 下次启动再问。

在 Linux 上，卡片上是 **下载**：下载新文件，解压后盖掉旧的。你的备注、设置和存档都会留着。

不想等到下次启动？**设置 › 更新 › 检查更新** 会马上检查。

更新后会显示 *已更新到 X。* 如果出了问题，它会说明原因，你可以自己从 [Releases](https://github.com/mistersprinkles1/woth2-toybox/releases/latest) 下载新的 zip。

点击顶栏里的 **更新内容** 看改了什么。

## 东西存在哪里

- 你的备注、图钉和设置留在你电脑上 Toybox 自己的文件夹里，从不写进你的游戏存档。
- 「存档」页面上做的副本放在 `%LOCALAPPDATA%\woth2-toybox\backups`。
- 想在另一台电脑或手机上也有你的备注？打开 [云存档](Settings-zhs#云存档)。
