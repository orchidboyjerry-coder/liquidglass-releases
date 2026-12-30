<p align="center">
  <img src="./assets/icon.png" width="112" height="112" alt="BigBBoy Liquid Glass 紫色碎晶蝴蝶" />
</p>

<h1 align="center">BigBBoy Liquid Glass</h1>

<p align="center">
  <strong>Codex、Grok Bot、Obsidian 与 Telegram 液态玻璃主题 · Windows x64 · <code>v3.3.49</code></strong><br/>
  作者 <a href="https://github.com/orchidboyjerry-coder"><strong>oRCHIDBOY92JERRy</strong></a> · 2026 年 12 月 30 日
</p>

<p align="center">
  <a href="https://github.com/orchidboyjerry-coder/liquidglass-releases/releases/latest/download/LiguidGlass.exe"><strong>下载最新版 LiguidGlass.exe</strong></a> ·
  <a href="https://github.com/orchidboyjerry-coder/liquidglass-releases/releases/tag/v3.3.49">本版发行页</a> ·
  <a href="#首次使用">首次使用</a> ·
  <a href="#使用声明">使用声明</a>
</p>

<p align="center">
  <a href="./README.md"><strong>简体中文</strong></a> · <a href="./README.en.md">English</a> · <a href="./README.ja.md">日本語</a> · <a href="./README.ko.md">한국어</a> · <a href="./README.de.md">Deutsch</a> · <a href="./README.fr.md">Français</a> · <a href="./README.es.md">Español</a> · <a href="./README.pt-BR.md">Português (BR)</a>
</p>

> [!IMPORTANT]
> **BigBBoy 系列新许可 · 仅限个人免费使用，严禁任何形式的商业用途**
>
> [个人免费使用许可协议](./LICENSE) 禁止直接或间接商用，包括企业内部使用、付费服务、商业捆绑与转售。
>
> 本仓库自许可变更起按新协议发布的内容适用新条款。已发布的 v3.3.48 仍适用[原 MIT 许可证](./notices/MIT-LiquidGlass.txt)，此前授予的权利不变。

**一个紫色蝴蝶托盘，管理 Codex、Obsidian、Grok Bot 和 Telegram。** 一键打开已安装的应用，切换浅色、深色或跟随 Windows，还能把 Obsidian 的关系图谱带到 Codex 主界面和右侧阅览器。

> **已经在用 BigBBoy Liquid Glass？** 右击托盘中的紫色蝴蝶，选择「检查更新」。看完更新说明再确认，支持直升的旧版无需逐个安装中间版本。新用户请保留文件名 `LiguidGlass.exe`，第三个字母是 **g**。

## v3.3.49 更新了什么

- **减少图谱绘制开销。** 在 Codex 主界面与右侧阅览器中，画布对齐且没有节点高亮时，动态图谱会减少整层画面的重复复制。
- **让左右两栏的位置保持一致。** 两栏共用同一组节点位置，减少重复同步通知。修复图谱移动后，鼠标首次移入右侧阅览器时节点可能跳回旧位置的问题。
- **保留原有视觉效果。** 节点、连线、悬停高亮、拖拽以及浅色、深色和跟随系统模式均保留。隔离测试中，72 幅对照画面一致。实际流畅度取决于设备和负载。

<details>
<summary>核对 v3.3.49 下载文件</summary>

- [下载指定版本 · LiguidGlass.exe](https://github.com/orchidboyjerry-coder/liquidglass-releases/releases/download/v3.3.49/LiguidGlass.exe) · 2,718,208 字节
- SHA-256 `2EDB52D40D14E62DA2C94E7BB7864AC63ADCFF9CAC56A5FCC07C4A976553DFEC`
- [官方自动更新清单](https://github.com/orchidboyjerry-coder/liquidglass-releases/releases/download/v3.3.49/latest.json)

</details>

<details>
<summary>v3.3.48 更新了什么</summary>

- **从托盘直接打开软件。** 点「一键打开全部软件」即可打开尚未运行的客户端。只想切到某个窗口时，点对应的软件名。美化暂时连不上时，也会尽量沿用原账户正常打开。
- **Codex** 修复微软商店版已安装却找不到启动入口的问题，保留原账户资料目录和启动参数。
- **Obsidian** 尚未选库也能先打开客户端。打开知识库后，接入窗口会自动刷新可选列表。
- **Grok Bot** 修复常用快捷方式带正确端口却被误报为连接冲突的问题。
- **Telegram** 支持复制主题路径并打开设置，分开显示主题文件、原生窗框和聊天主题的状态。
- **延迟接入可继续恢复。** 在同一次托盘运行期间，已授权的启动或连接请求遇到资料暂时不可读时，会降低重试频率，等资料恢复后继续。撤销授权或账户发生变化时，需要重新核对。

</details>

## 四款软件的视觉效果

| 应用 | 能看到什么 |
| --- | --- |
| **Codex** | 半透明侧栏、对话区和右侧内嵌阅览器。表格保留细分隔线，通过、部分通过和失败用绿、琥珀、红三色区分。 |
| **Obsidian** | 玻璃质感的工作区与侧栏，保留原生关系图谱的节点、连线和运动。可按知识库选择是否接入。 |
| **Grok Bot** | 标题栏、会话列表、输入区与聊天气泡采用统一配色。长文自动折行，宽代码块可横向滚动。 |
| **Telegram Desktop** | 窗框与聊天主题分别处理。窗框呈现玻璃层次，聊天区使用配套的实底配色，方便阅读。 |

### 哪些效果会联动

**四款应用的外观**　从「外观」选择浅色、深色或跟随系统。已接入的界面随之切换。Telegram 会同步窗框和主题文件，聊天区以客户端实际应用为准。

**Obsidian ↔ Codex**　打开已授权知识库的关系图谱，伴侣插件连接后，Codex 背景可显示同一组节点和连线。在 Codex 图谱上悬停或拖动节点，Obsidian 中的对应节点也会响应。

**Codex 主界面 ↔ 右侧阅览器**　支持图谱的内嵌页面与主界面共享图谱位置和悬停高亮，连线可跨左右两栏延续。Grok Bot 和 Telegram 只联动外观，不显示知识库图谱。

> 图谱可能显示笔记名称。录屏或分享窗口前，请先检查画面中的内容。

### 浅色与深色预览

以下沿用项目已有的 Codex 与 Grok Bot 主题示例，画面使用示例文字。

<p align="center">
  <img src="./assets/demo-light.png" alt="浅色主题示例，冷调蓝绿与透明玻璃层次" width="780" /><br/>
  <sub>浅色 · 冷调蓝绿与通透玻璃</sub>
</p>

<p align="center">
  <img src="./assets/demo-dark.png" alt="深色主题示例，黑曜石底色与分层面板" width="780" /><br/>
  <sub>深色 · 黑曜石底色与分层面板</sub>
</p>

## 首次使用

1. 下载 [LiguidGlass.exe](https://github.com/orchidboyjerry-coder/liquidglass-releases/releases/latest/download/LiguidGlass.exe)，放在一个固定、可写的文件夹中，双击运行。四款客户端需自行安装。程序内部分位置仍显示原名 LiquidGlass。
2. 在统一接入窗口选择应用，只勾选你信任的 Obsidian 知识库。按需选择同时打开应用，点击「一键打开并美化」或「保存并接入」。
3. 右击紫色蝴蝶查看每款应用的状态。需要调整时进入「管理接入」。如需开机登录后自动运行管理器，勾选「登录时启动 LiquidGlass」。

| 遇到的提示 | 怎么做 |
| --- | --- |
| Codex 或 Grok Bot 等待接入 | 两款软件使用本机回环调试连接。仅在可信电脑上授权。按提示准备重开，先保存工作，等显示「已准备好」再正常退出相应客户端，保持 BigBBoy Liquid Glass 运行。 |
| Obsidian 等待样式确认 | 在已授权的库中按需允许社区插件、启用伴侣和样式片段，打开关系图谱。 |
| Telegram 窗框已生效，聊天区没有变化 | 进入「管理接入」→「复制并打开设置」，在 Telegram 的聊天背景设置中从文件选择，粘贴路径并应用。实际生效后再点「我已在客户端应用」。请勿把文件发送到聊天。 |

同一安装、账户和可信入口保持有效时，通常无需重复授权。客户端更新后若从原生入口打开却没有建立连接，请保存工作、正常退出客户端，再从紫色蝴蝶打开。

## 使用声明

[BigBBoy 个人免费使用许可协议 1.0](./LICENSE) · [v3.3.48 原许可及版权声明](./notices/MIT-LiquidGlass.txt)

**品牌与署名**　BigBBoy 是系列品牌，本软件由 oRCHIDBOY92JERRy 署名发布。未经授权，请勿以 BigBBoy、oRCHIDBOY92JERRy 或紫色蝴蝶 Logo 暗示官方合作、授权或背书。

BigBBoy Liquid Glass 是独立的第三方工具，与 Codex、Obsidian、Grok Bot 和 Telegram 的开发方没有隶属关系。本仓库提供 Windows 发行文件和使用说明。
