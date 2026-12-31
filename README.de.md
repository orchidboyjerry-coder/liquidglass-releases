<p align="center">
  <img src="./assets/icon.png" alt="BigBBoy Liquid Glass Logo" width="112" />
</p>

<h1 align="center">BigBBoy Liquid Glass</h1>

<p align="center">
  <strong>Rust-basiertes Werkzeug für Liquid-Glass-Designs und einen verknüpften Wissensgraphen in vier Apps unter Windows x64 · <code>v3.3.50</code></strong><br/>
  Autor <a href="https://github.com/orchidboyjerry-coder"><strong>oRCHIDBOY92JERRy</strong></a>
</p>

<p align="center">
  <a href="./README.md">简体中文</a> · <a href="./README.en.md">English</a> · <a href="./README.ja.md">日本語</a> · <a href="./README.ko.md">한국어</a> · <a href="./README.de.md"><strong>Deutsch</strong></a> · <a href="./README.fr.md">Français</a> · <a href="./README.es.md">Español</a> · <a href="./README.pt-BR.md">Português (BR)</a>
</p>

<p align="center">
  <a href="https://github.com/orchidboyjerry-coder/liquidglass-releases/releases/latest/download/LiguidGlass.exe"><strong>⬇ LiguidGlass.exe herunterladen</strong></a> ·
  <a href="https://github.com/orchidboyjerry-coder/liquidglass-releases/releases/tag/v3.3.50">Zur Veröffentlichung v3.3.50</a>
</p>

> [!IMPORTANT]
> **BigBBoy · Nur für den persönlichen Gebrauch kostenlos. Jede Form der kommerziellen Nutzung ist streng untersagt.**
>
> Die [Lizenz](./LICENSE) untersagt jede direkte oder indirekte kommerzielle Nutzung, auch den internen Einsatz in Unternehmen, kostenpflichtige Dienste, kommerzielle Bündelung und Weiterverkauf.
>
> Die Regeln gelten für neu unter dieser Lizenz veröffentlichte Inhalte. Für v3.3.48 gilt weiterhin die [ursprüngliche MIT-Lizenz](./notices/MIT-LiquidGlass.txt). Bereits erteilte Rechte bleiben bestehen.

Über den violetten Schmetterling im Infobereich verwaltest du Codex, Obsidian, Grok Bot und Telegram Desktop. Wähle die Apps und Tresore aus, denen du vertraust. Das Programm merkt sich deine Auswahl und stellt die Verbindung wieder her, sobald die Voraussetzungen erfüllt sind.

## Neu in v3.3.50

**Flüssigere Graphenbewegung und bessere Synchronisierung zwischen den Fenstern**

- **Gleichmäßigere Bewegung.** Rust gibt den gemeinsamen Zeitablauf vor. Zwischen zwei von Obsidian gemeldeten Positionen zeichnet Codex Zwischenpositionen. Dadurch ruckelt der Graph im Hintergrund weniger.
- **Farbwechsel unterbrechen die Bewegung nicht mehr.** Wenn du den Mauszeiger über einen Knoten bewegst, lassen sich Hervorhebung und Farbe aktualisieren, ohne die Bewegung des ganzen Graphen zurückzusetzen.
- **Beide Bereiche bleiben synchron.** Das Hauptfenster und die eingebettete Ansicht rechts nutzen dieselbe Zeitachse. Gerät eine Ansicht in Rückstand, kann sie unabhängig aufholen.
- **Weniger doppelte Arbeit.** Bleibt die Graphenstruktur gleich, werden nur geänderte Knoteneigenschaften übertragen. Die Trefferprüfung verwendet Speicher erneut, sodass weniger Daten verarbeitet und weniger Speicherblöcke angefordert werden müssen.
- **Die Darstellung bleibt erhalten.** Alle Knoten, Kanten, Leuchteffekte, Ziehgesten, Glasschichten, Transparenzen sowie der helle und der dunkle Modus bleiben erhalten.

> Im Test mit 60 Hz, 153 Knoten und 261 Kanten wurden in den ersten 18 Sekunden links etwa 56 und rechts 60 Positionsänderungen pro Sekunde gezeichnet. Unter v3.3.49 waren es auf beiden Seiten rund 26. Die Messung erfasst die gezeichneten Knotenpositionen. Je nach Hardware, Größe des Graphen und Auslastung der Apps kann es weiterhin zu kurzen Pausen kommen.

<details>
<summary>Download von v3.3.50 prüfen</summary>

- [Diese Version herunterladen · LiguidGlass.exe](https://github.com/orchidboyjerry-coder/liquidglass-releases/releases/download/v3.3.50/LiguidGlass.exe) · 2.733.056 Byte
- SHA-256 `1D79F182AEA964F655C0F0340100BDD701D879C1D1B8805B12B9AE56F20F3A16`
- [Update-Manifest](https://github.com/orchidboyjerry-coder/liquidglass-releases/releases/latest/download/latest.json)

</details>

## Funktionen und Bedienung

| App | Darstellung und Funktionen |
| --- | --- |
| **Codex** | Seitenleiste, Unterhaltungen und die eingebettete Ansicht rechts erhalten transparente Glasschichten. Feine Linien gliedern Tabellen. Grün, Bernstein und Rot kennzeichnen bestandene, teilweise bestandene und fehlgeschlagene Prüfungen. |
| **Obsidian** | Arbeitsbereich und Seitenleisten erhalten eine Glasoptik. Knoten, Verbindungen, Farben und Bewegungen des nativen Graphen bleiben erhalten. Du gibst jeden Tresor einzeln frei. Die betroffenen Einstellungen werden vor der Aktivierung von Begleit-Plugin und Stilen gesichert. |
| **Grok Bot** | Die native Titelleiste, die Seitenleiste, das Eingabefeld und die Sprechblasen folgen dem hellen oder dunklen Design. Lange Texte werden automatisch umgebrochen. Breite Codeblöcke lassen sich horizontal scrollen. |
| **Telegram Desktop** | Der native Fensterrahmen erhält eine Glasoptik. Der Chat behält einen undurchsichtigen Hintergrund, damit kein Text durchscheint. Rahmen und Chat-Design haben getrennte Statusanzeigen. |

### Ein Graph für beide Bereiche

Öffne die Graphenansicht in einem freigegebenen Tresor. Sobald das Plugin verbunden ist, erscheinen die echten Knoten und Verbindungen in Codex. Hauptfenster und unterstützte Seiten der rechten Ansicht teilen Positionen, Hervorhebungen und Linien. Wenn du in Codex auf einen Knoten zeigst oder ihn ziehst, reagiert auch der entsprechende Knoten in Obsidian. Grok Bot und Telegram übernehmen nur das Design.

> Im Graphen können Notiznamen sichtbar sein. Prüfe die Anzeige vor einer Aufnahme oder Bildschirmfreigabe.

### Screenshots

Die Vorschauen von Grok Bot und Codex unten wurden mit den echten Theme-Stilen der Version v3.3.44 und Beispieltext gerendert.

<p align="center">
  <img src="./assets/demo-light.png" alt="Heller Modus" width="780" /><br/>
  <sub><b>Heller Modus</b> · Kühles, durchscheinendes silbergraues Glas</sub>
</p>

<p align="center">
  <img src="./assets/demo-dark.png" alt="Dunkler Modus" width="780" /><br/>
  <sub><b>Dunkler Modus</b> · Feine Glasschichten auf ruhigem dunklem Grund</sub>
</p>

## Installation und erste Schritte

1. Installiere zuerst die gewünschten Desktop-Apps. Speichere `LiguidGlass.exe` unter diesem Namen in einem festen, beschreibbaren Ordner und starte die Datei per Doppelklick. Der dritte Buchstabe ist ein kleines **g**. Das Menü ist auf vereinfachtem Chinesisch.
2. Unterstützte Apps werden automatisch erkannt. Wähle Apps und vertrauenswürdige Tresore aus. Klicke auf 保存并接入 (Speichern und verbinden) oder 一键打开并美化 (Öffnen und anwenden). Über 管理接入 (Verbindungen verwalten) kannst du die Auswahl ändern.
3. Klicke mit der rechten Maustaste auf den violetten Schmetterling. 一键打开全部软件 öffnet alle installierten unterstützten Apps. Über den Namen öffnest du eine einzelne App oder wechselst zu ihr. Unter 外观 wählst du Hell, Dunkel oder die Windows-Einstellung. 登录时启动 LiquidGlass aktiviert den Start bei der Anmeldung.

### Verbindungen und Updates

| Schritt | Vorgehen |
| --- | --- |
| **Vorbereitung** | Codex und Grok Bot verwenden eine lokale Loopback-Verbindung. Erteile die Freigabe nur auf einem vertrauenswürdigen PC. Ist ein Neustart der App erforderlich, speichere deine Arbeit, warte auf 已准备好 (Bereit) und beende die App regulär. Lass den Manager laufen. |
| **Obsidian** | Erlaube Community-Plugins nur in vertrauenswürdigen Tresoren. Aktiviere bei Bedarf das Begleit-Plugin und das CSS-Snippet. Öffne den Tresor bei Bedarf erneut und rufe die Graphenansicht auf. |
| **Telegram Desktop** | Wähle in 管理接入 den Eintrag 复制并打开设置 (Pfad kopieren und Einstellungen öffnen). Füge den Pfad in Telegram bei der Dateiauswahl für den Chat-Hintergrund ein und wende das Design an. Bestätige erst danach mit 我已在客户端应用. Sende die Datei nicht im Chat. Der Manager merkt sich den Pfad und aktualisiert die Designdatei. Telegram entscheidet über die tatsächliche Anzeige. |
| **Erneut verbinden** | Freigegebene Apps verbinden sich beim Öffnen in der Regel erneut. Fehlt nach einem Update die Verbindung, speichere deine Arbeit, beende die App normal und öffne sie über den Schmetterling. Änderungen an Konto, Installation oder Verknüpfung können eine erneute Bestätigung erfordern. |
| **Aktualisieren** | Wähle 检查更新 (Nach Updates suchen) oder 更新到 v3.3.50. Prüfe die Versionsnummern und Änderungen. Erst 确认更新 startet den Download und die Prüfung. Mit 暂不更新 oder durch Schließen des Fensters behältst du die aktuelle Version. Unterstützte ältere Versionen lassen sich direkt aktualisieren. |

## Kurzübersicht

| Ziel | So geht's |
| --- | --- |
| Starten | `LiguidGlass.exe` doppelklicken. Das Programm läuft im Infobereich. |
| Verbindungsstatus prüfen | Tray-Menü öffnen · ● verbunden, ○ nicht verbunden |
| Hell oder dunkel wählen | Tray-Menü → 外观 (Erscheinungsbild) |
| Telegram-Theme-Datei finden | Tray-Menü → Telegram |
| Auf neue Version aktualisieren | Tray-Menü → 检查更新 (Nach Updates suchen) |
| Beenden | Tray-Menü → 退出 (Beenden) |

## Frühere Versionen

<details>
<summary>Neu in v3.3.49</summary>

- **Weniger Aufwand beim Zeichnen.** Wenn die Zeichenflächen im Codex-Hauptfenster und im rechten Anzeigebereich übereinanderliegen und kein Knoten hervorgehoben ist, kopiert die Anwendung seltener die gesamte Ebene des animierten Graphen.
- **Einheitliche Knotenpositionen.** Beide Bereiche nutzen dieselben Koordinaten. Das vermeidet doppelte Meldungen. Nach einer Bewegung des Graphen springen die Knoten nicht mehr zurück, wenn der Mauszeiger zum ersten Mal in den rechten Bereich wechselt.
- **Vertraute Optik und Bedienung.** Knoten, Verbindungslinien, Hervorhebung per Maus, Ziehen und die Modi Hell, Dunkel und System bleiben erhalten. Im isolierten Test stimmten alle 72 Vergleichsbilder überein. Die Leistung hängt von Gerät und Auslastung ab.

</details>

<details>
<summary>Versionshinweise v3.3.48</summary>

Im Infobereich kannst du alle vier Apps auf einmal öffnen oder eine einzelne auswählen. Die Store-Version von Codex wird beim Start wieder erkannt. Grok Bot meldet keinen falschen Portkonflikt mehr. Obsidian startet auch ohne Vault-Auswahl. Bei Telegram siehst du den Status von Fensterrahmen und Chat-Design getrennt.

</details>

<details>
<summary>Versionshinweise v3.3.44</summary>

**BigBBoy Liquid Glass v3.3.44** bringt vier Apps in einen klaren Liquid-Glass-Stil, dessen heller und dunkler Modus gemeinsam umschalten.

### Highlights

1. **Aufgeräumtere Grok-Bot-Chats**: Eingabeleiste und Antwortvorschau wurden verbessert. Fälschliche Blasen um Chattext und Seitenleistenvorschauen sowie über den Rand laufender Text wurden behoben.
2. **Übersichtlichere Codex-Tabellen**: Falsch eingefärbte Tabellen wurden behoben. Die Farben folgen Statusänderungen, sodass bestanden, teilweise und fehlgeschlagen sofort erkennbar sind.
3. **Stabilere Verbindungen**: Die Häufung kurzer Verbindungen durch eine zu früh neu startende Seitenerkennung wurde behoben.
4. **Flüssigere Theme-Synchronisierung**: Das gemeinsame Umschalten zwischen hell und dunkel sowie der Graphwechsel zwischen mehreren Obsidian-Vaults wurden verbessert.
5. **Zuverlässigere Updates**: Die Versionsnummer in App, Dateieigenschaften und Update-Manifest ist vereinheitlicht, und die Wiederherstellung nach fehlgeschlagenen Updates wurde verbessert.

</details>

## Lizenz

**Nur für den persönlichen Gebrauch kostenlos. Jede Form der kommerziellen Nutzung ist streng untersagt.**

[BigBBoy · Lizenz für den persönlichen Gebrauch 1.0](./LICENSE) · [Frühere Lizenz und Urheberrecht (v3.3.48)](./notices/MIT-LiquidGlass.txt)

Dieses Repository enthält die Windows-Programmdatei und die Anleitung. BigBBoy Liquid Glass ist ein unabhängiges Drittanbieterwerkzeug ohne Verbindung zu den Anbietern der unterstützten Apps.
