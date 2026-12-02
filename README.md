# WhatTodo

![Version](https://img.shields.io/badge/version-1.8.0-blue)
![WoW Interface](https://img.shields.io/badge/WoW-12.1.7%20Midnight-orange)
![Lua](https://img.shields.io/badge/Lua-5.1-blue)
![License](https://img.shields.io/badge/license-MIT-green)

> 🇫🇷 [Français](#français) · 🇬🇧 [English](#english)

---

## Français

### Présentation

WhatTodo est un addon World of Warcraft (Midnight, 12.1.7) qui affiche une **liste de tâches** se réinitialisant automatiquement selon leur fréquence. Chaque tâche et son état de complétion sont persistés **par personnage** via AceDB.

Les resets ont lieu à **5h00, heure serveur** :

| Fréquence | Reset |
|-----------|-------|
| Quotidienne | tous les jours à 5h |
| Hebdomadaire | chaque mercredi à 5h |
| Mensuelle | le 1er de chaque mois à 5h |

L'état « fait / à faire » est déduit de la dernière complétion comparée à la borne de reset courante : au passage de 5h, les tâches concernées redeviennent « à faire » toutes seules.

L'interface est en **français** sur les clients FR et en **anglais** partout ailleurs (selon la locale du jeu).

### Installation

1. Télécharger la dernière release (fichier ZIP)
2. Extraire le dossier `WhatTodo` dans :
   ```
   World of Warcraft/_retail_/Interface/AddOns/
   ```
3. Lancer le jeu et activer **WhatTodo** dans le gestionnaire d'addons

### Utilisation

#### Affichage

Une fenêtre au style parchemin liste les tâches groupées par fréquence (Quotidiennes / Hebdomadaires / Mensuelles). Chaque en-tête de section indique l'avancement (par exemple « Quotidiennes 3/7 ») et le compte à rebours jusqu'au prochain reset. Un clic sur l'en-tête replie ou déplie la section, et cet état est mémorisé par personnage. Cocher une case marque la tâche comme faite. La fenêtre est déplaçable par glisser-déposer et sa position est mémorisée.

#### Bouton minimap

Un bouton « parchemin » apparaît autour de la minicarte :

| Action | Résultat |
|--------|----------|
| Clic gauche | Affiche / masque la liste |
| Clic droit | Ouvre le panel de gestion |

L'infobulle indique le nombre de tâches restantes par fréquence.

#### Panel de gestion

Choisir une fréquence, saisir un libellé, cliquer sur **Ajouter**. Chaque tâche existante peut être renommée, recatégorisée ou supprimée, et les flèches en début de ligne la font monter ou descendre dans sa fréquence.

La section **Templates de tâches** importe des listes prêtes à l'emploi, catégorie par catégorie. Le template du patch en cours (Midnight 12.1.7 : L'invasion des Aqir, Labyrinthe de Kindo'jan, raid de Kith'ix, recherches d'Orin, Les Voies temporelles turbulentes VI, Voile d'hiver, Entrelacs de l'histoire) regroupe tout ce qui reste d'actualité pendant le patch et change à chaque patch. Le template **Essentiels** regroupe les activités qui restent d'un patch à l'autre : Grand Coffre, Mythique+, Gouffres abondants, événement bonus de la semaine, logement et Comptoir. Le bouton **Retirer la sélection** supprime les tâches importées depuis les catégories cochées.

#### Options

Les options se trouvent dans **Échap > Options > AddOns > WhatTodo**, ou s'ouvrent avec `/wt options`. Elles valent pour tous les personnages du compte.

| Option | Effet |
|--------|-------|
| Thème | Parchemin, Parchemin sombre, Sombre minimaliste, Blizzard ou Transparent |
| Tâches faites | Afficher normalement, griser et barrer (par défaut) ou masquer |
| Verrouiller la position | Empêche de déplacer la fenêtre |
| Échelle | Taille de la fenêtre, de 50 % à 200 % |
| Opacité du fond | Transparence du fond et du bord, le texte reste opaque |
| Masquer en combat | Cache la liste pendant les combats et la réaffiche ensuite |

#### Commandes

| Commande | Effet |
|----------|-------|
| `/wt` | Affiche / masque la liste |
| `/wt config` | Ouvre le panel de gestion |
| `/wt options` | Ouvre les options |

### Développement

Les vérifications tournent dans une image Docker, il suffit donc d'avoir Docker, `make` et Python 3.

| Commande | Effet |
|----------|-------|
| `make check` | Lance toutes les vérifications, comme la CI |
| `make syntax` | Compile chaque fichier Lua sans l'exécuter |
| `make lint` | Lance luacheck sur le code de l'addon et les tests |
| `make test` | Lance la suite de tests Busted et les tests des scripts de `tools/` |
| `make check-packaging` | Vérifie que chaque fichier du `.toc` est bien empaqueté |
| `make check-version` | Vérifie que le `.toc`, le badge du README et le `CHANGELOG.md` portent la même version |

La CI lance ces mêmes cibles sur chaque push et chaque pull request.

---

## English

### Overview

WhatTodo is a World of Warcraft addon (Midnight, 12.1.7) that displays a **to-do list** which resets automatically based on each task's frequency. Tasks and their completion state are stored **per character** through AceDB.

Resets happen at **5:00 AM server time**:

| Frequency | Reset |
|-----------|-------|
| Daily | every day at 5am |
| Weekly | every Wednesday at 5am |
| Monthly | on the 1st of each month at 5am |

The done/to-do state is derived from the last completion time versus the current reset boundary: when 5am passes, the relevant tasks re-arm on their own.

The interface is shown in **French** on FR clients and in **English** everywhere else (based on the game locale).

### Installation

1. Download the latest release (ZIP file)
2. Extract the `WhatTodo` folder into:
   ```
   World of Warcraft/_retail_/Interface/AddOns/
   ```
3. Launch the game and enable **WhatTodo** in the addon manager

### Usage

#### Display

A parchment-style window lists tasks grouped by frequency (Daily / Weekly / Monthly). Each section header shows your progress (for example "Daily 3/7") and a countdown to the next reset. Clicking a header folds or unfolds the section, and that state is saved per character. Ticking a checkbox marks a task as done. The window is draggable and its position is saved.

#### Minimap button

A scroll-style button appears around the minimap:

| Action | Result |
|--------|--------|
| Left-click | Toggle the list |
| Right-click | Open the management panel |

The tooltip shows the number of remaining tasks per frequency.

#### Management panel

Pick a frequency, type a label, click **Add**. Each existing task can be renamed, re-categorized or deleted, and the arrows at the start of each row move it up or down within its frequency.

The **Task templates** section imports ready-made lists, one category at a time. The current patch template (Midnight 12.1.7: Aqir Invasion, Labyrinth of Kindo'jan, Kith'ix raid, Orin's research, Turbulent Timeways VI, Winter Veil, Talebound) holds everything still current during the patch and is replaced with each patch. The **Essentials** template gathers the activities that carry over from one patch to the next: Great Vault, Mythic+, Bountiful Delves, weekly bonus event, housing and Trading Post. **Remove selected** deletes the tasks imported from the ticked categories.

#### Settings

Settings live in **Esc > Options > AddOns > WhatTodo**, or open with `/wt options`. They apply to every character on the account.

| Setting | Effect |
|---------|--------|
| Theme | Parchment, Dark parchment, Minimal dark, Blizzard or Transparent |
| Completed tasks | Show normally, grey out and strike through (default), or hide |
| Lock window position | Prevents the window from being dragged |
| Scale | Window size, from 50% to 200% |
| Background opacity | Transparency of the background and border; text stays opaque |
| Hide in combat | Hides the list during combat and brings it back afterwards |

#### Commands

| Command | Effect |
|---------|--------|
| `/wt` | Toggle the list |
| `/wt config` | Open the management panel |
| `/wt options` | Open the settings |

### Development

The checks run inside a Docker image, so Docker, `make` and Python 3 are all you need.

| Command | Effect |
|---------|--------|
| `make check` | Run every check, as the CI does |
| `make syntax` | Compile every Lua file without running it |
| `make lint` | Run luacheck on the addon code and the tests |
| `make test` | Run the Busted test suite and the tests of the `tools/` scripts |
| `make check-packaging` | Check that every file of the `.toc` is packaged |
| `make check-version` | Check that the `.toc`, the README badge and `CHANGELOG.md` carry the same version |

The CI runs these same targets on every push and pull request.

---

## License

MIT — see [LICENSE](LICENSE).
