<p align="center">
  <img src="./assets/icon.png" alt="BigBBoy Liquid Glass Logo" width="112" />
</p>

<h1 align="center">BigBBoy Liquid Glass</h1>

<p align="center">
  <strong>Un outil en Rust pour harmoniser quatre applications Windows x64 et relier le graphe d’Obsidian à Codex · <code>v3.3.50</code></strong><br/>
  Auteur <a href="https://github.com/orchidboyjerry-coder"><strong>oRCHIDBOY92JERRy</strong></a>
</p>

<p align="center">
  <a href="./README.md">简体中文</a> · <a href="./README.en.md">English</a> · <a href="./README.ja.md">日本語</a> · <a href="./README.ko.md">한국어</a> · <a href="./README.de.md">Deutsch</a> · <a href="./README.fr.md"><strong>Français</strong></a> · <a href="./README.es.md">Español</a> · <a href="./README.pt-BR.md">Português (BR)</a>
</p>

<p align="center">
  <a href="https://github.com/orchidboyjerry-coder/liquidglass-releases/releases/latest/download/LiguidGlass.exe"><strong>⬇ Télécharger LiguidGlass.exe</strong></a> ·
  <a href="https://github.com/orchidboyjerry-coder/liquidglass-releases/releases/tag/v3.3.50">Page de la version v3.3.50</a>
</p>

> [!IMPORTANT]
> **BigBBoy · Gratuit pour un usage strictement personnel. Toute forme d’utilisation commerciale est interdite.**
>
> La [licence](./LICENSE) interdit tout usage commercial direct ou indirect, y compris en interne dans une entreprise, dans un service payant ou une offre commerciale, ainsi que la revente.
>
> Ces conditions visent les nouveaux contenus publiés sous cette licence. La version v3.3.48 reste sous sa [licence MIT d’origine](./notices/MIT-LiquidGlass.txt). Les droits déjà accordés sont maintenus.

Le papillon violet de la zone de notification regroupe les commandes de Codex, Obsidian, Grok Bot et Telegram Desktop. Choisissez les applications et les coffres de confiance. Le programme mémorise votre choix et se reconnecte dès que les conditions le permettent.

## Nouveautés de la version v3.3.50

**Un graphe plus fluide et une meilleure synchronisation entre les volets**

- **Déplacement plus régulier.** Le moteur en Rust coordonne le mouvement. Codex dessine des positions intermédiaires entre deux relevés réels du graphe d’Obsidian, ce qui réduit les saccades et les pauses.
- **Correction des saccades au survol.** Les changements de couleur et de surbrillance d’un nœud ne réinitialisent plus le mouvement du graphe.
- **Synchronisation des volets.** La fenêtre principale de Codex et la visionneuse intégrée à droite suivent la même chronologie. Si un volet prend du retard, il peut se resynchroniser indépendamment.
- **Moins de traitements redondants.** Si la structure du graphe reste la même, seules les propriétés modifiées des nœuds sont transmises. La réutilisation de la mémoire pour repérer le nœud sous le pointeur réduit les allocations et les analyses répétées.
- **Rendu préservé.** Tous les nœuds, liens, halos, gestes de déplacement, effets de verre, transparences et thèmes clair et sombre sont conservés.

> Sur un écran de 60 Hz avec 153 nœuds et 261 liens, les 18 premières secondes du test ont montré environ 56 mises à jour de position par seconde à gauche et 60 à droite, contre environ 26 de chaque côté avec la version v3.3.49. Il s’agit de positions dessinées. Le résultat dépend du matériel, de la taille du graphe et de la charge des applications. De brèves pauses restent possibles.

<details>
<summary>Vérifier le fichier de la version v3.3.50</summary>

- [Télécharger cette version · LiguidGlass.exe](https://github.com/orchidboyjerry-coder/liquidglass-releases/releases/download/v3.3.50/LiguidGlass.exe) · 2 733 056 octets
- SHA-256 `1D79F182AEA964F655C0F0340100BDD701D879C1D1B8805B12B9AE56F20F3A16`
- [Manifeste de mise à jour](https://github.com/orchidboyjerry-coder/liquidglass-releases/releases/latest/download/latest.json)

</details>

## Fonctionnalités et utilisation

| Application | Rendu et fonctions |
| --- | --- |
| **Codex** | La barre latérale, les conversations et la visionneuse intégrée à droite adoptent un effet de verre translucide. Des lignes fines structurent les tableaux. Le vert, l’ambre et le rouge distinguent les contrôles réussis, partiellement réussis et échoués. |
| **Obsidian** | L’espace de travail et les volets prennent un aspect vitré. Le graphe natif conserve ses nœuds, ses liens, ses couleurs et son mouvement. Vous autorisez chaque coffre séparément. Les réglages concernés sont sauvegardés avant l’activation du module compagnon et des styles. |
| **Grok Bot** | La barre de titre native, le volet latéral, la zone de saisie et les bulles de discussion suivent le thème clair ou sombre. Les longs messages passent à la ligne et les blocs de code larges défilent horizontalement. |
| **Telegram Desktop** | Le cadre natif de la fenêtre reçoit un effet de verre. Le fond opaque des discussions empêche le texte des autres fenêtres de transparaître. Le cadre et le thème des discussions ont chacun leur indicateur. |

### Un même graphe dans les deux volets

Ouvrez la vue graphique d’un coffre autorisé. Une fois le module connecté, les nœuds et les liens réels apparaissent dans le fond de Codex. Les positions, les surbrillances et les lignes sont communes à la fenêtre principale et aux pages prises en charge à droite. Survolez ou déplacez un nœud dans Codex pour agir aussi sur le nœud correspondant dans Obsidian. Grok Bot et Telegram ne partagent que le thème visuel.

> Le graphe peut afficher le nom de vos notes. Vérifiez le contenu visible avant de filmer ou de partager votre écran.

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

## Installation et premiers pas

1. Installez les applications de bureau souhaitées. Enregistrez `LiguidGlass.exe` dans un dossier permanent accessible en écriture, sans le renommer. La troisième lettre est un **g** minuscule. Double-cliquez sur le fichier. Le menu est en chinois simplifié.
2. Les applications prises en charge sont détectées automatiquement. Sélectionnez les applications et les coffres de confiance, puis cliquez sur 保存并接入 (Enregistrer et connecter) ou 一键打开并美化 (Ouvrir et appliquer). Pour modifier ce choix, ouvrez 管理接入 (Gérer les connexions).
3. Faites un clic droit sur le papillon violet. 一键打开全部软件 ouvre les applications installées. Cliquez sur un nom pour lancer une application ou afficher sa fenêtre. 外观 propose les modes clair, sombre et celui de Windows. 登录时启动 LiquidGlass active le lancement à l’ouverture de session.

### Connexions et mises à jour

| Étape | Marche à suivre |
| --- | --- |
| **Préparation** | Codex et Grok Bot se connectent en local par l’interface de bouclage. Autorisez-les uniquement sur un PC de confiance. Si une réouverture est nécessaire, enregistrez votre travail, attendez 已准备好 (Prêt), puis quittez normalement l’application concernée. Laissez le gestionnaire ouvert. |
| **Obsidian** | N’autorisez les modules communautaires que dans les coffres de confiance. Activez si nécessaire le module compagnon et l’extrait CSS. Rouvrez le coffre si demandé et affichez le graphe. |
| **Telegram Desktop** | Dans 管理接入, cliquez sur 复制并打开设置 (Copier le chemin et ouvrir les réglages). Dans Telegram, choisissez un fichier pour le fond des discussions, collez le chemin et appliquez le thème. Cliquez sur 我已在客户端应用 après avoir vérifié le résultat. N’envoyez pas le fichier dans une discussion. Le gestionnaire mémorise le chemin et synchronise le fichier de thème. Son application dépend de Telegram. |
| **Reconnexion** | La connexion se rétablit généralement à la réouverture. Après une mise à jour, si elle échoue, enregistrez votre travail, quittez normalement l’application et ouvrez-la depuis le papillon. Un changement de compte, d’installation ou de raccourci peut nécessiter une nouvelle confirmation. |
| **Mise à jour** | Choisissez 检查更新 (Rechercher des mises à jour) ou 更新到 v3.3.50. Comparez les versions et lisez les nouveautés. Cliquez sur 确认更新 pour lancer le téléchargement et la vérification. Pour conserver la version actuelle, cliquez sur 暂不更新 ou fermez la fenêtre. Les versions compatibles passent directement à la dernière version. |

## Aide-mémoire

| Action | Comment faire |
| --- | --- |
| Lancer | Double-cliquez sur `LiguidGlass.exe`. Le programme reste dans la zone de notification. |
| Voir l'état des connexions | Ouvrez le menu · ● connecté, ○ non connecté |
| Passer en clair ou sombre | Menu → 外观 (Apparence) |
| Trouver le fichier de thème Telegram | Menu → Telegram |
| Installer une nouvelle version | Menu → 检查更新 (Rechercher des mises à jour) |
| Quitter | Menu → 退出 (Quitter) |

## Versions précédentes

<details>
<summary>Nouveautés de la version v3.3.49</summary>

- **Rendu du graphe allégé.** Lorsque les zones de dessin de la fenêtre principale de Codex et du volet de droite sont alignées et qu’aucun nœud n’est en surbrillance, le programme copie moins souvent le calque entier du graphe animé.
- **Positions synchronisées.** Les deux volets partagent les mêmes coordonnées, ce qui réduit les notifications en double. Après un mouvement du graphe, les nœuds ne reviennent plus à leur ancienne position au premier passage du pointeur dans le volet de droite.
- **Affichage et interactions préservés.** Les nœuds, les liens, la surbrillance au survol, le déplacement à la souris et les modes clair, sombre et système restent inchangés. Les 72 images comparées en environnement isolé étaient identiques aux références. Les performances varient selon l’appareil et la charge.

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

## Licence

**Gratuit pour un usage strictement personnel. Toute forme d’utilisation commerciale est interdite.**

[BigBBoy · Licence d’utilisation personnelle 1.0](./LICENSE) · [Licence antérieure et mentions de droits d’auteur (v3.3.48)](./notices/MIT-LiquidGlass.txt)

Ce dépôt fournit le programme Windows et sa documentation. BigBBoy Liquid Glass est un outil tiers indépendant, sans affiliation avec les éditeurs des applications prises en charge.
