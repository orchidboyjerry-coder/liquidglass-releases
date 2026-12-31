<p align="center">
  <img src="./assets/icon.png" width="112" height="112" alt="BigBBoy Liquid Glass 紫色碎晶蝴蝶" />
</p>

<h1 align="center">BigBBoy Liquid Glass</h1>

<p align="center">
  <strong>为 Windows x64 上的四款桌面应用提供液态玻璃主题与动态图谱联动，核心采用 Rust · <code>v3.3.50</code></strong><br/>
  作者 <a href="https://github.com/orchidboyjerry-coder"><strong>oRCHIDBOY92JERRy</strong></a> · 2026 年 12 月 31 日
</p>

<p align="center">
  <a href="https://github.com/orchidboyjerry-coder/liquidglass-releases/releases/latest/download/LiguidGlass.exe"><strong>下载最新版 LiguidGlass.exe</strong></a> ·
  <a href="https://github.com/orchidboyjerry-coder/liquidglass-releases/releases/tag/v3.3.50">本版发行页</a> ·
  <a href="#首次使用">首次使用</a> ·
  <a href="#使用声明">使用声明</a>
</p>

<p align="center">
  <a href="./README.md"><strong>简体中文</strong></a> · <a href="./README.en.md">English</a> · <a href="./README.ja.md">日本語</a> · <a href="./README.ko.md">한국어</a> · <a href="./README.de.md">Deutsch</a> · <a href="./README.fr.md">Français</a> · <a href="./README.es.md">Español</a> · <a href="./README.pt-BR.md">Português (BR)</a>
</p>

> [!IMPORTANT]
> **BigBBoy · 仅允许个人免费使用，严禁任何形式的商业用途。**
>
> [个人免费使用许可协议](./LICENSE) 禁止直接或间接商用，包括企业内部使用、付费服务、商业捆绑与转售。
>
> 本仓库自许可变更起按新协议发布的内容适用新条款。已发布的 v3.3.48 仍适用[原 MIT 许可证](./notices/MIT-LiquidGlass.txt)，此前授予的权利不变。

右击系统托盘中的紫色蝴蝶，就能管理 Codex、Obsidian、Grok Bot 和 Telegram Desktop。选好信任的应用和知识库后，程序会记住选择，在条件具备时自动连接。

## v3.3.50 更新了什么

**动态图谱更流畅，跨窗口联动更自然**

- **节点连续移动。** Rust 统一协调运动时间，在 Obsidian 相邻两次真实坐标之间补出中间位置，减少 Codex 背景图谱逐格跳动和重复停顿。
- **修复悬停后突然变卡。** 节点高亮或颜色变化时，原有运动可以继续，不必因为外观变化重新建立整张图。
- **左右两栏保持同步。** Codex 主界面与右侧内嵌阅览器共用运动时间轴。如果其中一页短暂落后，它可以单独恢复到最新图谱。
- **减少重复工作。** 图谱结构不变时，只传递有变化的节点属性，复用鼠标命中网格的存储，减少重复解析和内存分配。
- **保留全部视觉效果。** 真实节点、连线、光晕、拖拽、液态玻璃材质、透明度和浅深色主题均保留。

> 在一台 60 Hz 显示器、153 个节点、261 条连线的电脑上，相较 v3.3.49，前 18 秒的有效运动更新从左右每秒约 26 次提升至左侧约 56 次、右侧约 60 次。这是绘制侧的节点位置变化统计。实际效果因硬件、图谱规模及客户端负载而异，宿主繁忙时仍可能短暂停顿。

<details>
<summary>核对 v3.3.50 下载文件</summary>

- [下载指定版本 · LiguidGlass.exe](https://github.com/orchidboyjerry-coder/liquidglass-releases/releases/download/v3.3.50/LiguidGlass.exe) · 2,733,056 字节
- SHA-256 `1D79F182AEA964F655C0F0340100BDD701D879C1D1B8805B12B9AE56F20F3A16`
- [官方自动更新清单](https://github.com/orchidboyjerry-coder/liquidglass-releases/releases/latest/download/latest.json)

</details>

## 四款软件的视觉效果

| 应用 | 功能与效果 |
| --- | --- |
| **Codex** | 透明侧栏、对话区和右侧内嵌阅览器使用分层液态玻璃。表格保留细分隔线，状态文字用绿、琥珀、红区分通过、部分通过和失败。 |
| **Obsidian** | 工作区和侧栏使用玻璃材质。保留原生关系图谱的节点、连线、运动与主题色。每个知识库单独授权，先备份相关设置，再启用伴侣插件和样式。 |
| **Grok Bot** | 原生标题栏、侧栏、输入区和聊天气泡使用统一的浅深色主题。长文自然换行，宽代码块可在块内横向滚动。 |
| **Telegram Desktop** | 原生窗框呈现玻璃层次，聊天区保持实底，避免底层文字透出。窗框状态和配套主题文件的应用状态分别显示。 |

### 哪些效果会联动

打开已授权库的原生关系图谱，伴侣连接后，Codex 背景会显示真实节点与连线。主界面与支持的右侧阅览器共用图谱位置、悬停高亮和关联连线。在 Codex 图谱上悬停或拖拽，Obsidian 中的对应节点也会响应。Grok Bot 与 Telegram 只联动外观。

> 图谱可能显示笔记名称。录屏或分享窗口前，请先检查画面。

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

1. 先安装需要的桌面客户端。下载 `LiguidGlass.exe`，保留文件名（第三个字母是小写 **g**），放在固定、可写的文件夹内，双击运行。部分界面仍沿用 LiquidGlass 名称。
2. 程序会自动识别支持的应用。在统一接入窗口选择应用及信任的 Obsidian 库，点「保存并接入」或「一键打开并美化」。以后可从紫色蝴蝶的「管理接入」调整。
3. 右击紫色蝴蝶，用「一键打开全部软件」启动已安装的客户端，或点应用名称切换窗口。「外观」可选浅色、深色或跟随 Windows，也可按需勾选「登录时启动 LiquidGlass」。

### 连接与更新

| 提示 | 操作 |
| --- | --- |
| **连接准备** | Codex 和 Grok Bot 通过本机回环连接。仅在可信电脑上授权。若提示准备重开，先保存工作，等显示「已准备好」再正常退出相应客户端，保持管理器运行。 |
| **Obsidian** | 只在信任的知识库中按需允许社区插件，启用伴侣和样式片段。如有提示，正常重开知识库，再打开关系图谱。 |
| **Telegram Desktop** | 初次在「管理接入」点「复制并打开设置」，在 Telegram 聊天背景设置中从文件选择，粘贴路径并应用。确认生效后再点「我已在客户端应用」。不要把文件发到聊天。此后会记住绑定并同步浅深色主题文件，聊天区以客户端实际应用为准。 |
| **自动恢复** | 安装位置、账户和可信入口不变时，已授权的应用重开后通常自动恢复。若客户端升级后未连接，请保存工作、正常退出，再从紫色蝴蝶打开。身份或权限变化时可能要重新确认。 |
| **直接升级** | 右击紫色蝴蝶，点「检查更新」或「更新到 v3.3.50」。查看版本号与更新说明后，点「确认更新」才下载并校验新版。点「暂不更新」或关闭可保留当前版本。支持直升的版本无需逐个安装中间版本。 |

## 历史更新

<details>
<summary>v3.3.49 更新了什么</summary>

- **减少图谱绘制开销。** 在 Codex 主界面与右侧阅览器中，画布对齐且没有节点高亮时，动态图谱会减少整层画面的重复复制。
- **让左右两栏的位置保持一致。** 两栏共用同一组节点位置，减少重复同步通知。修复图谱移动后，鼠标首次移入右侧阅览器时节点可能跳回旧位置的问题。
- **保留原有视觉效果。** 节点、连线、悬停高亮、拖拽以及浅色、深色和跟随系统模式均保留。隔离测试中，72 幅对照画面一致。实际流畅度取决于设备和负载。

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

## 使用声明

**仅允许个人免费使用，严禁任何形式的商业用途。**

[BigBBoy · 个人使用许可 1.0](./LICENSE) · [历史许可与版权 (v3.3.48)](./notices/MIT-LiquidGlass.txt)

品牌为 BigBBoy，作者为 oRCHIDBOY92JERRy。未经许可，请勿用品牌名、署名或紫色蝴蝶标志暗示合作、授权或背书。BigBBoy Liquid Glass 是独立的第三方工具，与上述客户端的开发方没有隶属关系。本仓库提供 Windows 发行文件和使用说明。
