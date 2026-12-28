<p align="center">
  <img src="./assets/icon.png" alt="LiquidGlass Logo" width="112" />
</p>

<h1 align="center">LiquidGlass</h1>

<p align="center">
  <strong>给 Codex、Grok Bot、Obsidian 和 Telegram 换上同一套液态玻璃外观的 Windows 小工具 (<code>v3.3.44</code>)</strong>
</p>

<p align="center">
  <a href="./README.md"><strong>简体中文</strong></a> · <a href="./README.en.md">English</a> · <a href="./README.ja.md">日本語</a> · <a href="./README.ko.md">한국어</a> · <a href="./README.de.md">Deutsch</a> · <a href="./README.fr.md">Français</a> · <a href="./README.es.md">Español</a> · <a href="./README.pt-BR.md">Português (BR)</a>
</p>

<p align="center">
  <a href="https://github.com/orchidboyjerry-coder/liquidglass-releases/releases/download/v3.3.44/LiquidGlass.exe"><strong>⬇ 下载 LiquidGlass.exe</strong></a>
</p>

> [!NOTE]
> **效果展示**
> 下面的 Grok Bot 和 Codex 画面是用本版真实主题样式渲染的演示画面，内容为示例文字。

---

## v3.3.44 版本说明

**LiquidGlass v3.3.44** —— 四款软件统一成同一套清透的液态玻璃风格，浅色和深色一起切换。

### 本版亮点

1. **Grok Bot 聊天更干净**: 优化输入栏和回复预览，修好聊天正文和侧栏预览被误套气泡、长文字冲出边框的问题。
2. **Codex 表格更好认**: 修好表格被误染色的问题，状态结论变化后颜色会跟着更新，通过、部分通过和未通过一眼分清。
3. **连接更稳**: 修好双页发现循环提前重入造成的密集短连接。
4. **主题联动更顺**: 改进浅色和深色的联动切换，以及 Obsidian 多个知识库之间的图谱切换。
5. **更新更可靠**: 统一了程序、文件属性和更新清单里的版本号，并改进更新失败后的恢复。

### 效果截图

<p align="center">
  <img src="./assets/demo-light.png" alt="浅色模式" width="780" /><br/>
  <sub><b>浅色模式</b> · 冷调银灰的通透玻璃质感</sub>
</p>

<p align="center">
  <img src="./assets/demo-dark.png" alt="深色模式" width="780" /><br/>
  <sub><b>深色模式</b> · 沉稳深色底上的细腻玻璃层次</sub>
</p>


### 说明

- 首次连接时，LiquidGlass 可能会重新启动 Codex 和 Grok Bot，请先保存手头的工作。
- 托盘菜单目前只有简体中文。
- 本仓库只提供编译好的程序，不包含源代码。

---

## 功能详解与操作指南

### 1. Codex 与内嵌浏览器

为 Codex 主界面和右侧内嵌浏览器套上统一的液态玻璃样式，背景里会显示 Obsidian 关系图谱。

### 2. Grok Bot

侧栏、聊天气泡、输入栏和标题栏都换成同一套玻璃配色。

### 3. Obsidian

自动为已登记的知识库加上玻璃外观样式和配套的图谱桥接插件，不改动你的笔记内容。

### 4. Telegram

生成配套的 Telegram 主题文件，把界面换成同一套玻璃配色，聊天背景保持素净。

### 5. 浅色与深色

在托盘的「外观」里选择浅色、深色或跟随 Windows 系统，各款软件一起切换。

### 6. 一键更新

托盘里点「检查更新」，确认后自动下载、校验、替换并重新启动。

---

## 常用操作速查表

| 想做什么 | 怎么操作 |
| --- | --- |
| 启动 | 双击 `LiquidGlass.exe`，它会待在系统托盘里 |
| 查看连接状态 | 打开托盘菜单，● 表示已连接，○ 表示未连接 |
| 切换浅色或深色 | 托盘菜单 → 外观 |
| 找到 Telegram 主题文件 | 托盘菜单 → Telegram（点击定位主题文件） |
| 升级到新版本 | 托盘菜单 → 检查更新 |
| 关闭 | 托盘菜单 → 退出 |

---

## 安装与首次上手

### 方式一：下载即用

1. 从 [GitHub Releases](https://github.com/orchidboyjerry-coder/liquidglass-releases/releases/tag/v3.3.44) 下载 `LiquidGlass.exe`。
2. 把它放进一个固定的文件夹，双击运行。
3. 打开 Codex、Grok Bot、Obsidian 或 Telegram，LiquidGlass 会自动连接。

### 方式二：已安装用户一键更新

已经在用 LiquidGlass 的话，直接在托盘菜单里点「检查更新」即可。

### 首次上手 3 步走

1. **确认连接**：打开托盘菜单，看各软件前面是不是 ●。
2. **选好外观**：在「外观」里选浅色、深色或跟随系统。
3. **应用 Telegram 主题**：在托盘里定位主题文件，再用 Telegram 打开并应用。

---

## 许可说明

LiquidGlass 以 MIT 许可证发布，完整条款见 [LICENSE](./LICENSE)。Codex、Grok Bot、Obsidian 和 Telegram 是各自所有者的产品，本工具与它们没有隶属关系。
