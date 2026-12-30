<p align="center">
  <img src="./assets/icon.png" alt="BigBBoy Liquid Glass Logo" width="112" />
</p>

<h1 align="center">BigBBoy Liquid Glass</h1>

<p align="center">
  <strong>Ein kleines Windows-Tool, das Codex, Grok Bot, Obsidian und Telegram einen einheitlichen Liquid-Glass-Look gibt (<code>v3.3.49</code>)</strong><br/>
  Autor <a href="https://github.com/orchidboyjerry-coder"><strong>oRCHIDBOY92JERRy</strong></a>
</p>

<p align="center">
  <a href="./README.md">简体中文</a> · <a href="./README.en.md">English</a> · <a href="./README.ja.md">日本語</a> · <a href="./README.ko.md">한국어</a> · <a href="./README.de.md"><strong>Deutsch</strong></a> · <a href="./README.fr.md">Français</a> · <a href="./README.es.md">Español</a> · <a href="./README.pt-BR.md">Português (BR)</a>
</p>

<p align="center">
  <a href="https://github.com/orchidboyjerry-coder/liquidglass-releases/releases/latest/download/LiguidGlass.exe"><strong>⬇ LiguidGlass.exe herunterladen</strong></a> ·
  <a href="https://github.com/orchidboyjerry-coder/liquidglass-releases/releases/tag/v3.3.49">Zur Veröffentlichung v3.3.49</a>
</p>

> [!IMPORTANT]
> **BigBBoy · Kostenlos nur für den persönlichen Gebrauch. Jede kommerzielle Nutzung ist untersagt.**
>
> Die [Lizenz](./LICENSE) untersagt jede direkte oder indirekte kommerzielle Nutzung, auch den internen Einsatz in Unternehmen, kostenpflichtige Dienste, kommerzielle Bündelung und Weiterverkauf.
>
> Die Regeln gelten für neu unter dieser Lizenz veröffentlichte Inhalte. Für v3.3.48 gilt weiterhin die [ursprüngliche MIT-Lizenz](./notices/MIT-LiquidGlass.txt). Bereits erteilte Rechte bleiben bestehen.

## Neu in v3.3.49

- **Weniger Aufwand beim Zeichnen.** Wenn die Zeichenflächen im Codex-Hauptfenster und im rechten Anzeigebereich übereinanderliegen und kein Knoten hervorgehoben ist, kopiert die Anwendung seltener die gesamte Ebene des animierten Graphen.
- **Einheitliche Knotenpositionen.** Beide Bereiche nutzen dieselben Koordinaten. Das vermeidet doppelte Meldungen. Nach einer Bewegung des Graphen springen die Knoten nicht mehr zurück, wenn der Mauszeiger zum ersten Mal in den rechten Bereich wechselt.
- **Vertraute Optik und Bedienung.** Knoten, Verbindungslinien, Hervorhebung per Maus, Ziehen und die Modi Hell, Dunkel und System bleiben erhalten. Im isolierten Test stimmten alle 72 Vergleichsbilder überein. Die Leistung hängt von Gerät und Auslastung ab.

<details>
<summary>Download von v3.3.49 prüfen</summary>

- [Diese Version herunterladen · LiguidGlass.exe](https://github.com/orchidboyjerry-coder/liquidglass-releases/releases/download/v3.3.49/LiguidGlass.exe) · 2.718.208 Byte
- SHA-256 `2EDB52D40D14E62DA2C94E7BB7864AC63ADCFF9CAC56A5FCC07C4A976553DFEC`
- [Update-Manifest](https://github.com/orchidboyjerry-coder/liquidglass-releases/releases/download/v3.3.49/latest.json)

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


### Hinweise

- Bei der ersten Verbindung kann BigBBoy Liquid Glass Codex und Grok Bot neu starten. Speichere vorher deine Arbeit.
- Das Tray-Menü gibt es derzeit nur auf vereinfachtem Chinesisch.
- Dieses Repository enthält nur das kompilierte Programm und keinen Quellcode.

---

## Funktionen und Bedienung

### 1. Codex und der eingebaute Browser

Wendet einen einheitlichen Liquid-Glass-Stil auf das Codex-Hauptfenster und den eingebauten Browser an und zeigt den Obsidian-Graphen im Hintergrund.

### 2. Grok Bot

Gestaltet Seitenleiste, Chatblasen, Eingabeleiste und Titelleiste in derselben Glaspalette.

### 3. Obsidian

Fügt freigegebenen Vaults die Glas-Stile und ein begleitendes Graph-Bridge-Plugin hinzu, ohne deine Notizen zu verändern.

### 4. Telegram

Erstellt ein passendes Telegram-Theme in derselben Glaspalette und behält einen schlichten Chathintergrund bei.

### 5. Hell und dunkel

Wähle im Tray unter Erscheinungsbild hell, dunkel oder Windows folgen, und die Apps wechseln gemeinsam.

### 6. Updates mit einem Klick

Wähle im Tray Nach Updates suchen. Nach deiner Bestätigung wird automatisch heruntergeladen, geprüft, ersetzt und neu gestartet.

---

## Kurzübersicht

| Ziel | So geht's |
| --- | --- |
| Starten | `LiguidGlass.exe` doppelklicken; es läuft im Infobereich |
| Verbindungsstatus prüfen | Tray-Menü öffnen: ● verbunden, ○ nicht verbunden |
| Hell oder dunkel wählen | Tray-Menü → 外观 (Erscheinungsbild) |
| Telegram-Theme-Datei finden | Tray-Menü → Telegram |
| Auf neue Version aktualisieren | Tray-Menü → 检查更新 (Nach Updates suchen) |
| Beenden | Tray-Menü → 退出 (Beenden) |

---

## Installation und erste Schritte

### Option 1: Herunterladen und starten

1. Lade `LiguidGlass.exe` von [GitHub Releases](https://github.com/orchidboyjerry-coder/liquidglass-releases/releases/tag/v3.3.49) herunter.
2. Lege die Datei in einen festen Ordner und doppelklicke sie.
3. Wähle die Apps aus und gib nur vertrauenswürdige Obsidian-Vaults frei. Wende das Chat-Design in Telegram an, bevor du es bestätigst.

### Option 2: Ein-Klick-Update für bestehende Nutzer

Wenn du BigBBoy Liquid Glass schon nutzt, wähle einfach 检查更新 (Nach Updates suchen) im Tray-Menü.

### Erste Schritte

1. **Verbindungen prüfen**: Öffne das Tray-Menü und achte auf ● vor jeder App.
2. **Look wählen**: Wähle unter Erscheinungsbild hell, dunkel oder System.
3. **Telegram-Theme anwenden**: Öffne den Speicherort der Theme-Datei über den Tray und wende sie in Telegram an.

---

## Lizenz

[BigBBoy Personal Non-Commercial License 1.0](./LICENSE)

Codex, Grok Bot, Obsidian und Telegram gehören ihren jeweiligen Eigentümern; dieses Tool steht in keiner Verbindung zu ihnen.
