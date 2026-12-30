<p align="center">
  <img src="./assets/icon.png" alt="BigBBoy Liquid Glass Logo" width="112" />
</p>

<h1 align="center">BigBBoy Liquid Glass</h1>

<p align="center">
  <strong>Un petit outil Windows qui donne à Codex, Grok Bot, Obsidian et Telegram le même style verre liquide (<code>v3.3.49</code>)</strong><br/>
  Auteur <a href="https://github.com/orchidboyjerry-coder"><strong>oRCHIDBOY92JERRy</strong></a>
</p>

<p align="center">
  <a href="./README.md">简体中文</a> · <a href="./README.en.md">English</a> · <a href="./README.ja.md">日本語</a> · <a href="./README.ko.md">한국어</a> · <a href="./README.de.md">Deutsch</a> · <a href="./README.fr.md"><strong>Français</strong></a> · <a href="./README.es.md">Español</a> · <a href="./README.pt-BR.md">Português (BR)</a>
</p>

<p align="center">
  <a href="https://github.com/orchidboyjerry-coder/liquidglass-releases/releases/latest/download/LiguidGlass.exe"><strong>⬇ Télécharger LiguidGlass.exe</strong></a> ·
  <a href="https://github.com/orchidboyjerry-coder/liquidglass-releases/releases/tag/v3.3.49">Page de la version v3.3.49</a>
</p>

> [!IMPORTANT]
> **BigBBoy · Gratuit pour un usage strictement personnel. Tout usage commercial est interdit.**
>
> La [licence](./LICENSE) interdit tout usage commercial direct ou indirect, y compris en interne dans une entreprise, dans un service payant ou une offre commerciale, ainsi que la revente.
>
> Ces conditions visent les nouveaux contenus publiés sous cette licence. La version v3.3.48 reste sous sa [licence MIT d’origine](./notices/MIT-LiquidGlass.txt). Les droits déjà accordés sont maintenus.

## Nouveautés de la version v3.3.49

- **Rendu du graphe allégé.** Lorsque les zones de dessin de la fenêtre principale de Codex et du volet de droite sont alignées et qu’aucun nœud n’est en surbrillance, le programme copie moins souvent le calque entier du graphe animé.
- **Positions synchronisées.** Les deux volets partagent les mêmes coordonnées, ce qui réduit les notifications en double. Après un mouvement du graphe, les nœuds ne reviennent plus à leur ancienne position au premier passage du pointeur dans le volet de droite.
- **Affichage et interactions préservés.** Les nœuds, les liens, la surbrillance au survol, le déplacement à la souris et les modes clair, sombre et système restent inchangés. Les 72 images comparées en environnement isolé étaient identiques aux références. Les performances varient selon l’appareil et la charge.

<details>
<summary>Vérifier le fichier de la version v3.3.49</summary>

- [Télécharger cette version · LiguidGlass.exe](https://github.com/orchidboyjerry-coder/liquidglass-releases/releases/download/v3.3.49/LiguidGlass.exe) · 2 718 208 octets
- SHA-256 `2EDB52D40D14E62DA2C94E7BB7864AC63ADCFF9CAC56A5FCC07C4A976553DFEC`
- [Manifeste de mise à jour](https://github.com/orchidboyjerry-coder/liquidglass-releases/releases/download/v3.3.49/latest.json)

</details>

<details>
<summary>Notes de version v3.3.48</summary>

Depuis la zone de notification, ouvrez les quatre applications ensemble ou sélectionnez-en une par son nom. Cette version corrige le lancement de Codex installé via le Microsoft Store et une fausse alerte de conflit dans Grok Bot. Obsidian peut démarrer avant le choix du coffre. Telegram distingue le cadre de la fenêtre du thème des discussions.

</details>

<details>
<summary>Notes de version v3.3.44</summary>

**BigBBoy Liquid Glass v3.3.44** réunit quatre applications dans un même style verre liquide limpide, avec des modes clair et sombre qui basculent ensemble.

### Points forts

1. **Discussions Grok Bot plus nettes**: Barre de saisie et aperçu de réponse améliorés ; correction des bulles parasites autour du texte et des aperçus de la barre latérale, ainsi que du texte qui débordait.
2. **Tableaux Codex plus lisibles**: Correction des tableaux mal teintés. Les couleurs suivent les changements d'état pour distinguer réussite, réussite partielle et échec.
3. **Connexions plus stables**: Correction des rafales de connexions courtes causées par une boucle de détection de pages relancée trop tôt.
4. **Synchronisation du thème plus fluide**: Amélioration du basculement clair/sombre synchronisé et du changement de graphe entre plusieurs coffres Obsidian.
5. **Mises à jour plus fiables**: Numéro de version unifié entre l'application, les propriétés du fichier et le manifeste de mise à jour, et meilleure récupération après un échec.

</details>

### Captures d'écran

Les aperçus de Grok Bot et Codex ci-dessous sont rendus avec les vrais styles de thème de la version v3.3.44 et du texte d'exemple.

<p align="center">
  <img src="./assets/demo-light.png" alt="Mode clair" width="780" /><br/>
  <sub><b>Mode clair</b> · Verre translucide gris argenté</sub>
</p>

<p align="center">
  <img src="./assets/demo-dark.png" alt="Mode sombre" width="780" /><br/>
  <sub><b>Mode sombre</b> · Fines couches de verre sur un fond sombre apaisé</sub>
</p>


### Remarques

- Lors de la première connexion, BigBBoy Liquid Glass peut redémarrer Codex et Grok Bot ; enregistrez d'abord votre travail.
- Le menu de la zone de notification n'est pour l'instant disponible qu'en chinois simplifié.
- Ce dépôt fournit uniquement le programme compilé et ne contient aucun code source.

---

## Fonctionnalités et utilisation

### 1. Codex et son navigateur intégré

Applique un style verre liquide uniforme à la fenêtre principale de Codex et à son navigateur intégré, avec le graphe Obsidian en arrière-plan.

### 2. Grok Bot

Habille la barre latérale, les bulles, la barre de saisie et la barre de titre avec la même palette de verre.

### 3. Obsidian

Ajoute les styles verre et un plugin compagnon de pont graphique à vos coffres autorisés, sans modifier vos notes.

### 4. Telegram

Crée un thème Telegram assorti dans la même palette de verre, en gardant un fond de discussion sobre.

### 5. Clair et sombre

Choisissez clair, sombre ou suivre Windows dans Apparence, et les applications basculent ensemble.

### 6. Mise à jour en un clic

Choisissez Rechercher des mises à jour. Après confirmation, le téléchargement, la vérification, le remplacement et le redémarrage sont automatiques.

---

## Aide-mémoire

| Action | Comment faire |
| --- | --- |
| Lancer | Double-cliquez sur `LiguidGlass.exe` ; il reste dans la zone de notification |
| Voir l'état des connexions | Ouvrez le menu : ● connecté, ○ non connecté |
| Passer en clair ou sombre | Menu → 外观 (Apparence) |
| Trouver le fichier de thème Telegram | Menu → Telegram |
| Installer une nouvelle version | Menu → 检查更新 (Rechercher des mises à jour) |
| Quitter | Menu → 退出 (Quitter) |

---

## Installation et premiers pas

### Option 1 : télécharger et lancer

1. Téléchargez `LiguidGlass.exe` depuis [GitHub Releases](https://github.com/orchidboyjerry-coder/liquidglass-releases/releases/tag/v3.3.49).
2. Placez-le dans un dossier fixe et double-cliquez dessus.
3. Sélectionnez les applications et autorisez uniquement les coffres Obsidian de confiance. Appliquez le thème dans Telegram avant de le confirmer.

### Option 2 : mise à jour en un clic pour les utilisateurs existants

Si vous utilisez déjà BigBBoy Liquid Glass, choisissez simplement 检查更新 (Rechercher des mises à jour) dans le menu.

### Premiers pas

1. **Vérifier les connexions** : ouvrez le menu et repérez ● devant chaque application.
2. **Choisir l'apparence** : clair, sombre ou système dans Apparence.
3. **Appliquer le thème Telegram** : localisez le fichier depuis le menu, puis ouvrez-le et appliquez-le dans Telegram.

---

## Licence

[BigBBoy Personal Non-Commercial License 1.0](./LICENSE)

Codex, Grok Bot, Obsidian et Telegram appartiennent à leurs propriétaires respectifs, et cet outil n'y est pas affilié.
