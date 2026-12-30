<p align="center">
  <img src="./assets/icon.png" alt="BigBBoy Liquid Glass Logo" width="112" />
</p>

<h1 align="center">BigBBoy Liquid Glass</h1>

<p align="center">
  <strong>A small Windows tool that gives Codex, Grok Bot, Obsidian and Telegram one shared liquid glass look (<code>v3.3.49</code>)</strong><br/>
  Author <a href="https://github.com/orchidboyjerry-coder"><strong>oRCHIDBOY92JERRy</strong></a>
</p>

<p align="center">
  <a href="./README.md">简体中文</a> · <a href="./README.en.md"><strong>English</strong></a> · <a href="./README.ja.md">日本語</a> · <a href="./README.ko.md">한국어</a> · <a href="./README.de.md">Deutsch</a> · <a href="./README.fr.md">Français</a> · <a href="./README.es.md">Español</a> · <a href="./README.pt-BR.md">Português (BR)</a>
</p>

<p align="center">
  <a href="https://github.com/orchidboyjerry-coder/liquidglass-releases/releases/latest/download/LiguidGlass.exe"><strong>⬇ Download LiguidGlass.exe</strong></a> ·
  <a href="https://github.com/orchidboyjerry-coder/liquidglass-releases/releases/tag/v3.3.49">Release page v3.3.49</a>
</p>

> [!IMPORTANT]
> **BigBBoy · Free for personal use only. All commercial use is prohibited.**
>
> The [personal use license](./LICENSE) prohibits direct and indirect commercial use, including internal business use, paid services, commercial bundling and resale.
>
> These terms cover new material released under this license. The published v3.3.48 retains its [original MIT license](./notices/MIT-LiquidGlass.txt). Prior grants remain in effect.

## What’s new in v3.3.49

- **Less work per frame.** The Codex main window and right-hand viewer make fewer copies of the entire graph layer when the canvases align and no node is highlighted.
- **Consistent node positions.** Both panes share one set of coordinates, reducing duplicate updates. Nodes no longer jump back to an earlier position when you first move the pointer into the viewer after the graph moves.
- **Same look and controls.** Nodes, links, hover highlights, dragging, and light, dark and system modes are unchanged. All 72 reference images matched in isolated tests. Performance varies by device and workload.

<details>
<summary>Verify the v3.3.49 download</summary>

- [Download this version · LiguidGlass.exe](https://github.com/orchidboyjerry-coder/liquidglass-releases/releases/download/v3.3.49/LiguidGlass.exe) · 2,718,208 bytes
- SHA-256 `2EDB52D40D14E62DA2C94E7BB7864AC63ADCFF9CAC56A5FCC07C4A976553DFEC`
- [Update manifest](https://github.com/orchidboyjerry-coder/liquidglass-releases/releases/download/v3.3.49/latest.json)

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


### Notes

- On first connection, BigBBoy Liquid Glass may restart Codex and Grok Bot, so save your work first.
- The tray menu is currently available in Simplified Chinese only.
- This repository provides the compiled program only and contains no source code.

---

## Features and How to Use

### 1. Codex and its built-in browser

Applies one liquid glass style to the Codex main window and its built-in browser, with the Obsidian graph shown in the background.

### 2. Grok Bot

Restyles the sidebar, chat bubbles, input bar and title bar in the same glass palette.

### 3. Obsidian

Adds the glass appearance styles and a companion graph bridge plugin to authorized vaults without changing your notes.

### 4. Telegram

Creates a matching Telegram theme in the same glass palette while keeping a plain chat background.

### 5. Light and dark

Pick light, dark or follow Windows under Appearance in the tray, and the apps switch together.

### 6. One-click updates

Choose Check for updates in the tray. After you confirm, it downloads, verifies, replaces and restarts automatically.

---

## Quick Reference

| Goal | How |
| --- | --- |
| Start | Double-click `LiguidGlass.exe`; it lives in the system tray |
| Check connection status | Open the tray menu: ● connected, ○ not connected |
| Switch light or dark | Tray menu → 外观 (Appearance) |
| Find the Telegram theme file | Tray menu → Telegram |
| Update to a new version | Tray menu → 检查更新 (Check for updates) |
| Quit | Tray menu → 退出 (Exit) |

---

## Installation and First Steps

### Option 1: Download and run

1. Download `LiguidGlass.exe` from [GitHub Releases](https://github.com/orchidboyjerry-coder/liquidglass-releases/releases/tag/v3.3.49).
2. Put it in a permanent folder and double-click it.
3. Choose the apps you want to connect and authorize only trusted Obsidian vaults. Apply the chat theme in Telegram before confirming it.

### Option 2: One-click update for existing users

If you already use BigBBoy Liquid Glass, just choose 检查更新 (Check for updates) in the tray menu.

### First steps

1. **Check connections**: open the tray menu and look for ● next to each app.
2. **Pick a look**: choose light, dark or follow system under Appearance.
3. **Apply the Telegram theme**: locate the theme file from the tray, then open and apply it in Telegram.

---

## License

[BigBBoy Personal Non-Commercial License 1.0](./LICENSE)

Codex, Grok Bot, Obsidian and Telegram belong to their respective owners, and this tool is not affiliated with them.
