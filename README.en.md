<p align="center">
  <img src="./assets/icon.png" alt="BigBBoy Liquid Glass Logo" width="112" />
</p>

<h1 align="center">BigBBoy Liquid Glass</h1>

<p align="center">
  <strong>Rust-powered liquid glass themes for four Windows x64 apps, with a live graph in Codex · <code>v3.3.50</code></strong><br/>
  Author <a href="https://github.com/orchidboyjerry-coder"><strong>oRCHIDBOY92JERRy</strong></a>
</p>

<p align="center">
  <a href="./README.md">简体中文</a> · <a href="./README.en.md"><strong>English</strong></a> · <a href="./README.ja.md">日本語</a> · <a href="./README.ko.md">한국어</a> · <a href="./README.de.md">Deutsch</a> · <a href="./README.fr.md">Français</a> · <a href="./README.es.md">Español</a> · <a href="./README.pt-BR.md">Português (BR)</a>
</p>

<p align="center">
  <a href="https://github.com/orchidboyjerry-coder/liquidglass-releases/releases/latest/download/LiguidGlass.exe"><strong>⬇ Download LiguidGlass.exe</strong></a> ·
  <a href="https://github.com/orchidboyjerry-coder/liquidglass-releases/releases/tag/v3.3.50">Release page v3.3.50</a>
</p>

> [!IMPORTANT]
> **BigBBoy · Free for personal use only. All forms of commercial use are strictly prohibited.**
>
> The [personal use license](./LICENSE) prohibits direct and indirect commercial use, including internal business use, paid services, commercial bundling and resale.
>
> These terms cover new material released under this license. The published v3.3.48 retains its [original MIT license](./notices/MIT-LiquidGlass.txt). Prior grants remain in effect.

Manage Codex, Obsidian, Grok Bot and Telegram Desktop from the purple butterfly in the system tray. Choose the apps and vaults you trust. The manager remembers your choices and reconnects when the apps are ready.

## What’s new in v3.3.50

**Smoother graph motion across the Codex window and viewer**

- **Smoother movement.** Rust coordinates a shared timeline. Codex draws intermediate positions between consecutive readings from the Obsidian graph, reducing visible steps and pauses.
- **Hovering no longer interrupts motion.** Highlight and color changes can reach a node without resetting animation across the whole graph.
- **Better synchronization.** The main pane and the embedded viewer on the right follow the same timeline. A pane that falls behind can catch up independently.
- **Less repeated work.** When the graph structure stays the same, the bridge sends only changed node properties alongside the coordinates. Reusing memory for pointer hit testing also reduces allocations.
- **Visuals preserved.** All nodes, links, glows, drag interactions, glass layers, transparency and light and dark themes remain intact.

> In a test with a 60 Hz display, 153 nodes and 261 links, the first 18 seconds showed about 56 motion updates per second on the left and 60 on the right, up from about 26 on each side in v3.3.49. These are changes in rendered node positions. Results vary with hardware, graph size and app load. Busy apps may still pause briefly.

<details>
<summary>Verify the v3.3.50 download</summary>

- [Download this version · LiguidGlass.exe](https://github.com/orchidboyjerry-coder/liquidglass-releases/releases/download/v3.3.50/LiguidGlass.exe) · 2,733,056 bytes
- SHA-256 `1D79F182AEA964F655C0F0340100BDD701D879C1D1B8805B12B9AE56F20F3A16`
- [Update manifest](https://github.com/orchidboyjerry-coder/liquidglass-releases/releases/latest/download/latest.json)

</details>

## Features and how to use them

| App | What you’ll see |
| --- | --- |
| **Codex** | The translucent sidebar, conversations and embedded viewer share a layered glass finish. Tables keep fine dividers. Green, amber and red text distinguish pass, partial and fail. |
| **Obsidian** | Glass surfaces frame the workspace and sidebar. The native graph keeps its nodes, links, motion and colors. You choose each vault separately. The manager backs up managed settings before enabling the companion and styles. |
| **Grok Bot** | The native title bar, sidebar, input area and chat bubbles follow the light or dark theme. Long messages wrap, and wide code blocks scroll horizontally. |
| **Telegram Desktop** | The native window frame gets a glass finish. Chats use an opaque background so text behind the window does not show through. The frame and chat theme have separate status indicators. |

### How the graph works across windows

Open the native graph in an authorized vault. Once the companion connects, real nodes and links appear behind Codex. The main pane and supported pages in the right-hand viewer share node positions, highlights and connecting lines. Hovering over a node or dragging it in Codex also affects the corresponding node in Obsidian. Grok Bot and Telegram share the visual theme only.

> The graph can show note names. Check what is visible before recording or sharing your screen.

### Screenshots

The Grok Bot and Codex previews below are rendered with the v3.3.44 theme styles and sample text.

<p align="center">
  <img src="./assets/demo-light.png" alt="Light mode" width="780" /><br/>
  <sub><b>Light mode</b> · Cool silver-gray, translucent glass</sub>
</p>

<p align="center">
  <img src="./assets/demo-dark.png" alt="Dark mode" width="780" /><br/>
  <sub><b>Dark mode</b> · Subtle glass layers on a calm dark base</sub>
</p>

## Installation and first steps

1. Install the desktop apps you want to use. Download `LiguidGlass.exe` and keep that filename, with a lowercase **g** as the third letter. Put it in a permanent writable folder and double-click it. The tray menu is in Simplified Chinese.
2. The manager detects supported apps. Select your apps and trusted Obsidian vaults, then choose 保存并接入 (Save and connect) or 一键打开并美化 (Open and apply). Use 管理接入 (Manage connections) to change your choices.
3. Right-click the purple butterfly. 一键打开全部软件 opens the installed apps together. Select an app by name to open it or bring it forward. 外观 switches between light, dark and the Windows setting. 登录时启动 LiquidGlass starts the manager at sign-in.

### Connections and updates

| Step | What to do |
| --- | --- |
| **Getting ready** | Codex and Grok Bot use a local loopback connection. Authorize them only on a trusted PC. If a restart is requested, save your work and wait for 已准备好 (Ready). Quit that app normally and leave the manager running. |
| **Obsidian** | Only enable community plugins in vaults you trust. Allow the companion and CSS snippet if prompted, reopen the vault if needed, then open Graph view. |
| **Telegram Desktop** | Under 管理接入, choose 复制并打开设置 (Copy path and open settings). In Telegram’s chat background settings, choose a file, paste the path and apply the theme. Select 我已在客户端应用 only after it takes effect. Do not send the file in a chat. The manager remembers the link and updates the light or dark theme file. Telegram controls the chat appearance. |
| **Reconnecting** | Authorized apps usually reconnect on reopening. If an app update breaks the connection, save your work, quit the app normally and open it from the butterfly. Changes to the account, installation or trusted shortcut may require confirmation. |
| **Updating** | Use 检查更新 (Check for updates) or 更新到 v3.3.50. Review both versions and the release notes. Only 确认更新 (Confirm) downloads and verifies the new file. Choose 暂不更新 (Later) or close the window to stay on the current version. Supported versions can upgrade directly. |

## Quick Reference

| Goal | How |
| --- | --- |
| Start | Double-click `LiguidGlass.exe`. It runs in the system tray. |
| Check connection status | Open the tray menu · ● connected, ○ not connected |
| Switch light or dark | Tray menu → 外观 (Appearance) |
| Find the Telegram theme file | Tray menu → Telegram |
| Update to a new version | Tray menu → 检查更新 (Check for updates) |
| Quit | Tray menu → 退出 (Exit) |

## Earlier releases

<details>
<summary>What’s new in v3.3.49</summary>

- **Less work per frame.** The Codex main window and right-hand viewer make fewer copies of the entire graph layer when the canvases align and no node is highlighted.
- **Consistent node positions.** Both panes share one set of coordinates, reducing duplicate updates. Nodes no longer jump back to an earlier position when you first move the pointer into the viewer after the graph moves.
- **Same look and controls.** Nodes, links, hover highlights, dragging, and light, dark and system modes are unchanged. All 72 reference images matched in isolated tests. Performance varies by device and workload.

</details>

<details>
<summary>v3.3.48 Release Notes</summary>

Open all four apps from the tray or switch to one by name. This release fixes Microsoft Store launch detection for Codex and a false connection conflict in Grok Bot. Obsidian can open before you select a vault. Telegram now shows separate status messages for the window frame and chat theme.

</details>

<details>
<summary>v3.3.44 Release Notes</summary>

**BigBBoy Liquid Glass v3.3.44** brings four apps into one clear liquid glass style, with light and dark modes that switch together.

### Highlights

1. **Cleaner Grok Bot chats**: Improved the input bar and reply preview, and fixed stray bubbles around chat text and sidebar previews, plus long text spilling past its frame.
2. **Clearer Codex tables**: Fixed wrongly tinted tables. Colors now follow status changes, so pass, partial and fail are easy to tell apart.
3. **Steadier connections**: Fixed the burst of short connections caused by a page-discovery loop re-entering too early.
4. **Smoother theme sync**: Improved linked light and dark switching and graph switching across multiple Obsidian vaults.
5. **More reliable updates**: Unified the version number across the app, file properties and update manifest, and improved recovery after a failed update.

</details>

## License

**Free for personal use only. All forms of commercial use are strictly prohibited.**

[BigBBoy · Personal use license 1.0](./LICENSE) · [Earlier license and copyright (v3.3.48)](./notices/MIT-LiquidGlass.txt)

This repository distributes Windows binaries and documentation. BigBBoy Liquid Glass is an independent third-party tool and is not affiliated with the developers of the supported apps.
