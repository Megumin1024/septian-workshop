<div align="center">
  <img src="assets/septian.png" width="100" alt="七耀工房的七晶星笔徽章">
  <h1>七耀工房 · Septian Workshop</h1>
  <p><strong>从利贝尔到卡尔瓦德，在一个窗口里找回你的冒险。</strong></p>
  <p>《轨迹》系列 13 作 · 存档管理与编辑 · 单机实时修改</p>
  <p>
    <a href="https://github.com/Megumin1024/septian-workshop/releases/latest"><img alt="最新正式版" src="https://img.shields.io/github/v/release/Megumin1024/septian-workshop?label=Release&amp;color=146c65"></a>
    <img alt="Windows x64" src="https://img.shields.io/badge/Windows-x64-173656">
    <img alt="简体中文" src="https://img.shields.io/badge/语言-简体中文-b17b2c">
    <a href="https://github.com/Megumin1024/septian-workshop/releases"><img alt="累计下载" src="https://img.shields.io/github/downloads/Megumin1024/septian-workshop/total?label=Downloads&amp;color=146c65"></a>
  </p>
  <p><a href="https://github.com/Megumin1024/septian-workshop/releases/latest"><strong>下载 Windows 便携版</strong></a>　·　<a href="#上手指南">上手指南</a>　·　<a href="#作品目录">作品目录</a>　·　<a href="https://github.com/Megumin1024/septian-workshop/issues/new">反馈问题</a></p>
</div>

![闪之轨迹Ⅳ存档库，可按地点、等级、米拉和时间区分进度](assets/library.jpg)

<p align="center"><sub>《闪之轨迹Ⅳ》存档库 · 使用演示数据，点击图片可查看大图</sub></p>

还记得想重温的是米修拉姆的那一晚，却记不清是第几个存档？输入地点，按时间或等级排序，给那一格点颗星。下次打开工房，点「收藏」就能找到它。

## 上手指南

1. 在 [GitHub 发布页](https://github.com/Megumin1024/septian-workshop/releases/latest) 展开 **Assets**，下载文件名以 `Septian-Workshop-` 开头的 **.exe**。放进可写文件夹，双击运行。GitHub 自动生成的 Source code 压缩包只含本页资料。
2. 选择作品，在游戏里手动另存一格，回到工房按 <kbd>F5</kbd> 刷新。找不到时按 <kbd>Ctrl</kbd> + <kbd>O</kbd> 手动打开，或用左下角「版本检测」核对文件。
3. 先在副本上试改一项，例如米拉。确认目标槽位和变更内容，写入后回到游戏读档检查。备份和差异对比在「存档管理」里。

> [!IMPORTANT]
> 请保存一份独立备份。离线编辑前先退出游戏，等云同步结束。实时修改只用于本地单机，换档前先断开连接。

## 在工房里能做什么

| 你想做的事 | 从这里开始 |
| --- | --- |
| 找回某场战斗前的进度 | **存档库** 按地点、文件名搜索，切换本作或全部作品，收藏关键节点 |
| 试一套新的角色配置 | **角色与队伍** 查看成长、战斗属性、装备与回路，按作品调整编队 |
| 补齐背包用品 | **物品资源** 搜索名称或编号，核对数量后批量补给 |
| 看清改了哪些数据 | **存档管理** 备份、对比、导入导出，写入前核对变更范围 |
| 边玩边查 | **内存修改** 选择作品，游戏读档后连接。按 <kbd>Ctrl</kbd> + <kbd>K</kbd> 查找功能，按 <kbd>F1</kbd> 查看快捷键 |

![闪之轨迹Ⅱ存档编辑页，左侧选择功能，中间浏览角色图鉴，右侧编辑黎恩的等级、经验与战斗资源](assets/editor-cs2.jpg)

<p align="center"><sub>《闪之轨迹Ⅱ》存档编辑 · 选中角色后，可在右侧调整等级、经验、HP、EP 和 CP（演示存档）</sub></p>

![黎之轨迹物品图鉴，未连接时也可以浏览物品和效果](assets/bag.jpg)

<p align="center"><sub>《黎之轨迹》物品图鉴 · 未连接游戏时也可以查阅物品效果</sub></p>

<details>
<summary><strong>展开查看更多界面 · 作品风景、功能搜索与软件更新</strong></summary>

### 空之轨迹 1st · 洛连特的风车

![暂无存档时的作品风景与手动打开入口](assets/sky.jpg)

### 在当前作品中查找功能

![黎之轨迹的快捷搜索菜单](assets/find.jpg)

### 设置与帮助

![界面缩放、作者、版本、GitHub 发布页与更新检查](assets/settings.jpg)

</details>

## 作品目录

| 地区与篇章 | 作品 |
| --- | --- |
| 利贝尔 | 空之轨迹 1st、空之轨迹 2nd、空之轨迹 3rd |
| 克洛斯贝尔 | 零之轨迹改、碧之轨迹改 |
| 埃雷波尼亚 | 闪之轨迹Ⅰ、Ⅱ、Ⅲ、Ⅳ |
| 帝国与自治州后日谈 | 创之轨迹 |
| 卡尔瓦德 | 黎之轨迹、黎之轨迹Ⅱ、界之轨迹 |

**收录作品不等于所有发行版都能使用全部功能。** 同一作的云豹、NISA 等版本可能使用不同存档格式和进程。以「版本检测」、连接卡支持列表和页面里的只读提示为准。部分数据表直接作用于安装目录，使用前请核对写入范围。

## 常见问题

**启动时提示缺少 WebView2？**  
安装 [Microsoft Edge WebView2 运行时](https://developer.microsoft.com/microsoft-edge/webview2/)，再重新启动。便携版面向 Windows x64，无需另装 Python。

**如何检查更新？**  
右上角齿轮 → 软件更新 → 检查更新。默认启动时自动检查，每天成功查询一次。可以关掉自动检查，继续手动查询。下载由你确认，程序会核对文件大小和 SHA-256。保存编辑、断开游戏并回到存档库后，再选择「启动新版」。旧文件会保留，记得更新快捷方式。

**存档会上传吗？**  
存档在本机处理。检查更新会访问本仓库的 GitHub Releases，查询时不发送存档。需要手动下载时，点击设置里的「GitHub 发布页」。

**遇到识别失败或无法写入？**  
请在 [Issues](https://github.com/Megumin1024/septian-workshop/issues/new) 里提供工房版本、游戏名称、发行平台、游戏版本和语言、操作步骤及提示原文。截图请遮住用户名、完整路径和账号信息，无需公开上传个人存档。

---

由 **[Megumin](https://github.com/Megumin1024)** 制作的非官方玩家工具。本仓库提供发行版与使用说明，程序源码未公开。游戏名称、角色与相关美术归 Nihon Falcom 及相应权利人所有。部分主题插画由 AI 绘制。界面图标来自 [Lucide](https://lucide.dev/)，授权说明随程序提供。

如果工房帮你找回了想重温的那一格存档，欢迎点亮一颗 Star。
