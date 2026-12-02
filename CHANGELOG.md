# Changelog

All notable changes to WhatTodo are documented here.

---

## [1.8.0]

### Added
- **Midnight 12.1.7 template**, selected by default, replacing Midnight 12.1.5. It now holds everything still current during the patch rather than only what the patch added: the four 12.1.5 categories with their labels unchanged (Aqir Invasion, Labyrinth of Kindo'jan, Raid, Orin's research), plus Events (Turbulent Timeways VI weekly Timewalking quest, Winter Veil's Greench daily) and Talebound (weekly cap, account)

### Changed
- Added `120107` to `## Interface` for WoW patch 12.1.7 — the addon is no longer flagged as out of date by the client
- The Essentials world event task is renamed "Weekly bonus event quest"

### Migration
- Tasks imported from the Midnight 12.1.5 template are moved to Midnight 12.1.7, keeping label, completion state and order, so "Remove selected" still finds them
- Essentials tasks imported as "World event weekly quest" (English or French label) take the new label. Unmarked and manual tasks are left alone

## [1.7.0]

### Added
- **Essentials template**: activities that carry over from one patch to the next, in two categories. Dungeons & Raid: Great Vault, Mythic+, Bountiful Delves. World: world event weekly quest, housing weekly quest (account), Trading Post (monthly, account)
- **Midnight 12.1.5 template**, selected by default, holding only what patch 12.1.5 added: Aqir Invasion (first Monstrosity kill of the week, daily run for the Research Enclave reputation), Labyrinth of Kindo'jan (Wah'du's weekly request, full nine-chamber run), The Unbinding of Kith'ix raid, Orin's research (Nebulous Voidcore, Ascendant Venomstones)
- Busted coverage for both templates (content, frequencies, scopes, both locales) and for the template migration

### Changed
- The Midnight S1 and S2 templates are removed, along with their locale keys. The patch template is meant to be replaced with each patch, while Essentials stays
- The template selector is labelled "Template" and the config section "Task templates", since Essentials is not a season
- Labels shared with the former S2 (Great Vault, Mythic+, Bountiful Delves, world event, housing) are kept word for word, so they are not imported twice

### Migration
- Tasks imported from the S1 and S2 templates are removed on load, except those covered by Essentials: they keep their completion state and order, are tagged `essentials` and take the current locale's label. Labels are recognised in English and French. Unmarked tasks (1.4.0 imports) are only matched against S1 labels; manual tasks and template tasks renamed by the player are left alone
- New migration steps: `char` v2 on `db.profile.tasks` (run by each character) and `global` v1 on `db.global.tasks` (run once per account)

### Notes
- French names confirmed on the FR client: "L'invasion des Aqir", "Vénithe ascendante". The other 12.1.5 names live in `Locales/frFR.lua` and may need adjusting
- Changelog popup triggered for this release (`CHANGELOG_VERSION` bumped to `1.7.0`)

---

## [1.6.0]

### Added
- **Settings panel**: WhatTodo now has an entry in Esc > Options > AddOns, also opened with `/wt options`. Settings are account-wide (`db.global.display`) and normalized on read by `Core/DisplaySettings.lua`, so a corrupted or hand-edited value falls back to a safe one (`UI/Options.lua`, built with AceConfig)
- **Themes**: Parchment (default), Dark parchment, Minimal dark, Blizzard and Transparent. Each theme is pure data in `Core/Themes.lua` (background, border, title/header/text/countdown/completed colours, text shadow); an unknown theme falls back to Parchment
- **Completed tasks**: shown normally, greyed out and struck through (default), or hidden. A section whose tasks are all done keeps its header
- **Section progress and folding**: each header shows `done/total` for its frequency, hidden tasks included. Clicking a header folds or unfolds the section; the state is saved per character (`db.char.display.collapsed`)
- **Window settings**: lock position, scale (50–200 %), background opacity (text stays opaque)
- **Hide in combat**: the list hides on `PLAYER_REGEN_DISABLED` and comes back on `PLAYER_REGEN_ENABLED` if it was shown. The saved shown/hidden state is never changed by combat, including after a `/reload` in combat
- **Task reordering**: up/down arrows on each row of the management panel. `Tasks.Move` renumbers the frequency before swapping, which removes the order ties between character and account tasks
- Busted coverage for settings normalization, themes (fields, both locales), `Tasks.Progress`, `Tasks.VisibleForDisplay` and `Tasks.Move` (`tests/DisplaySettings_test.lua`, `tests/Themes_test.lua`, `tests/Tasks_test.lua`)

### Changed
- `## Interface` now lists `120100, 120105`: the addon loads on both the current 12.1.0 client and the Midnight 12.1.5 patch
- A task moved to another frequency is placed at the end of that frequency
- `/wt` and the minimap button toggle the saved shown/hidden state; while hidden in combat, the change applies when combat ends
- The list is no longer recomputed by the 60 s ticker while it is hidden
- Section collapse icons and reorder arrows use native textures, since the game fonts have no ▸/▾/▲/▼ glyphs
- Load order: `Core/Themes.lua` and `Core/DisplaySettings.lua` now load before `Core/Tasks.lua`; `UI/Options.lua` after `UI/Display.lua`

### Notes
- No SavedVariables migration: the new fields come from AceDB defaults
- Changelog popup triggered for this release (`CHANGELOG_VERSION` bumped to `1.6.0`)

---

## [1.5.2]

### Fixed
- **Long task labels are no longer clipped**: the display window now computes its width from the widest rendered label instead of using a hardcoded 280px. Width is measured with `GetStringWidth()` during the layout pass (checkbox width and gaps included, colour codes excluded), rounded up to a 10px step so the frame does not jitter when a reset countdown changes length, then clamped between 280px and 40% of `UIParent:GetWidth()` — the same clamp shape already used for the height (`UI/Display.lua`)
- Labels that still exceed the cap are truncated with an ellipsis on a single line (`SetWordWrap(false)`), so row height and the existing height computation are unchanged. Hovering a truncated row shows a `GameTooltip` with the full label, account-wide `(account)` tag included

### Notes
- The viewport width is derived arithmetically from the frame (`width - 2 × 12`) rather than read back from the `ScrollFrame`, whose anchor has just been resized
- No new locale keys, no SavedVariables change, no `Core/` change — the Busted suite is unaffected
- Changelog popup is triggered for this release (`CHANGELOG_VERSION` bumped to `1.5.2` in `UI/ChangelogPopup.lua`, FR/EN strings updated)

---

## [1.5.1]

### Changed
- `## Interface` bumped to `120100` for the Midnight 12.1.0 patch (*Curse of Ula'tek*), as announced in the 1.5.0 notes
---

## [1.5.0]

### Added
- **Midnight Season 2 templates** (patch 12.1.0, *Curse of Ula'tek* — live 12 Aug 2026 EU, season start 19 Aug 2026 EU): 28 tasks across six categories, covering the three frequencies. Daily: Curse Surges & rares on the Coiled Isle, Cursed Fishing, Ral'kala bonus, Mythic 0 (which switches to a daily reset when the season opens). Weekly: The Venomous Abyss raid, Mythic+, the Tidebound Grotto lair, Nebulous Voidcore bonus roll, T8+ and Bountiful Delves, Great Vault, crest cap, Prey hunts, Zul'jarra's Forces renown, Corrosive Souls, Delver's / Preyhunter's Journeys, Conquest objective, profession treatise. Monthly: Trading Post / Traveler's Log
- **Season selector**: `Core/SeasonTemplates.lua` now holds an ordered list of seasons (`SeasonTemplates.seasons`, most recent first) instead of a single flat category list. A Dropdown in the config window switches between Midnight S2 and S1; the category checkboxes are rebuilt for the selected season (`UI/AdminPanel.lua`, `L.TPL_SEASON*` keys)
- **Two new template categories**: PvP and Professions (`L.TPL_CAT_PVP`, `L.TPL_CAT_CRAFT`)
- **Bulk removal of season tasks**: a "Remove selected" button deletes, behind a `StaticPopup` confirmation, the tasks matching the selected season and categories — the missing counterpart to Import when rolling from one season to the next (`SeasonTemplates.Remove`, `L.SEASON_REMOVE*` keys)
- **Template provenance**: `Tasks.Add` takes an optional fourth argument `templateSeason`, persisted on the task. Removal only targets tasks carrying the season's marker, or none at all (tasks imported with 1.4.0, or typed by hand with an identical label) — a task marked with a *different* season is always preserved, which is what protects the labels shared between S1 and S2 (Great Vault, Mythic+, housing weekly, world event, Timewalking)
- Busted coverage for season templates: structure, localization completeness, import dedup across seasons, and every removal path (`tests/SeasonTemplates_test.lua`, 18 specs)

### Changed
- `SeasonTemplates.GetCategories(seasonKey)` takes an optional season key (defaults to `SeasonTemplates.defaultSeason`); `SeasonTemplates.Import(seasonKey, categoryKeys)` gained a leading season argument. Both return empty / 0 for an unknown season
- Config window height raised to 600 to fit the season selector and the six categories

### Notes
- French labels reuse the official in-game names (Île Annelée, Abîme Venimeux, Autel des crochets, Grotte des Marées, Gouffres / Gouffres abondants, la Traque, Résurgences maudites, Pêche maudite, Forces de Zul'jarra, Noyau du Vide nébuleux, Âmes corrosives / Autel de la corrosion). Where no official French name was found, the English term is kept as-is (Vaults of Atal'Utek, Housing Endeavor)
- Season 2 wording is based on pre-patch information and should be checked against the live client; every label lives in the locale files. The crest terminology and the target Delve tier (T8) are the most likely to need adjusting
- `## Interface` deliberately stays at `120007` so the addon keeps loading on the live 12.0.7 client; it is to be bumped to `120100` when patch 12.1.0 goes live
- No SavedVariables migration is required: `templateSeason` is a new optional field, absent on existing tasks and handled as such

---

## [1.4.0]

### Added
- **Season task templates**: a "Season templates" section in the config window imports preset to-do lists for the current season (Midnight S1, 12.0.7), grouped into four categories — World, Dungeons & Raid, Reputation, Limited-time events. The user ticks the categories to import and clicks Import; re-importing is idempotent (existing labels are skipped, no duplicates). Hovering a category checkbox shows a `GameTooltip` previewing the tasks it would add (new `Core/SeasonTemplates.lua`, wired into `UI/AdminPanel.lua`, `L.SEASON_*` and `L.TPL_*` keys in both locales)
- `Core/SeasonTemplates.lua` keeps the curated content as pure data (ordered categories of `{ labelKey, frequency, scope }`) separate from the UI, reusing `Tasks.Add` / `Tasks.GetAll`; template labels go through `L.TPL_*` so the in-game wording can be corrected without touching logic
- `Core/SeasonTemplates.lua` added to the `.toc` (after `Core/Tasks.lua`) and to the Makefile `ADDON_FILES` packaging list

### Notes
- The Season 1 activity names are a best-effort starting point and may need adjusting to match live in-game wording — they are centralized in the locale files for easy editing. No SavedVariables migration is required (templates only call `Tasks.Add`)

---

## [1.3.0]

### Added
- **Account-wide tasks**: each task now has a `scope` (`char` or `account`). Account-wide tasks are shared across all characters with shared completion, stored in `db.global.tasks`; per-character tasks live in `db.profile.tasks`. Scope is picked from a dropdown when adding a task and shown as a badge in the panel and on the list (`Core/Tasks.lua`, `UI/AdminPanel.lua`, `UI/Display.lua`, new `L.SCOPE_*` keys)
- **Copy list between characters**: a "Profiles" section in the config window copies another character's task list onto the current one, using AceDB's native per-character profiles (`db:GetProfiles` / `db:CopyProfile`) (`UI/AdminPanel.lua`, `L.PROFILE_*` keys)
- **SavedVariables schema migration framework**: ordered, scope-aware migrations with per-scope version tracking (`db.char.dbVersion` replayed per character, `db.global.dbVersion` run once per account), run at init before any module reads the DB (`Core/Migrations.lua`, wired in `WhatTodo.lua`)
- Busted coverage for migrations and multi-scope tasks (`tests/Migrations_test.lua`, `tests/Tasks_test.lua`; `strtrim`/`GetServerTime`/`GetCurrentRegion` stubs added to `tests/mock_wow_api.lua`)

### Changed
- The database now uses **per-character profiles** instead of the shared `"Default"` profile (the `true` default-profile argument was dropped from `AceDB:New`). On upgrade, each character is switched to its own profile and its existing `db.char.tasks` are migrated into `db.profile.tasks` — **existing lists are preserved**. This is what makes per-character isolation and the copy-between-characters feature possible (`WhatTodo.lua`, migration v1 in `Core/Migrations.lua`)

### Upgrade notes
- Your current task list is kept automatically; it simply becomes your character's own profile. From now on, lists are per-character — create **Account** tasks for chores you want shared across every character, and use the **Profiles → Copy** action to clone a list onto another character.

---

## [1.2.1]

### Fixed
- No more `[ADDON_ACTION_FORBIDDEN] ClearTarget()` taint error on login after an update: the changelog popup no longer reassigns the global `StaticPopupDialogs`. The dialog is now registered at file load time (writing a single key) with `preferredIndex = 3` (`UI/ChangelogPopup.lua`)

---

## [1.2.0]

### Fixed
- Weekly reset day is now region-aware instead of being hardcoded to Wednesday: auto-detected via `GetCurrentRegion()` — Tuesday on US, Wednesday on EU, Thursday on KR/TW/CN (fallback Wednesday) (`Core/Reset.lua`). Daily (5:00) and monthly (1st) are unchanged

### Added
- `Reset.GetWeeklyResetWeekday(region)` (pure region→weekday mapping) and `Reset.GetCurrentRegion()`; `GetResetBoundary`/`GetNextReset`/`IsDone` take an optional `weeklyResetWday` argument so the reset day stays injectable and testable (`Core/Reset.lua`, wired in `Core/Tasks.lua` and `UI/Display.lua`)
- `tests/Reset_test.lua` Busted coverage for the region mapping and weekly boundaries; `_G.date` stub added to `tests/mock_wow_api.lua`
- `docs/ROADMAP.md` documenting the publication roadmap and per-feature status

---

## [1.1.0]

### Added
- Changelog popup shown once per account on the first login after an update, localized FR/EN from the client locale (`Core/Changelog.lua`, `UI/ChangelogPopup.lua`, `L.CHANGELOG_*` keys in `Locales/enUS.lua` and `Locales/frFR.lua`)
- Account-wide `db.global.lastSeenVersion` (first use of an AceDB global root) to track the last announced version; compared against the `CHANGELOG_VERSION` constant
- Unit-test infrastructure: Busted suite run under Docker (`Dockerfile.test`, `tests/mock_wow_api.lua`, `tests/Changelog_test.lua`)
- Packaging guard `tools/check-packaging.py` ensuring every script referenced in the `.toc` is shipped in the zip

### Changed
- `Makefile` switched from blind directory globbing to an explicit `ADDON_FILES` list (with a recursive `Libs/` walk), gated by the packaging guard before each build

---

## [1.0.3]

### Changed
- bump wow versikon

---

## [1.0.2]

### Changed
- Display window now resizes dynamically to fit the number of tasks instead of using a fixed height, and is capped at 80% of the screen height (`UI/Display.lua`)
- Beyond the cap, the task list becomes scrollable with the mouse wheel — tasks no longer overflow outside the frame when many are added

---

## [1.0.1]

### Added
- Localization (EN/FR): the UI language now follows the WoW client locale — English by default, French when `GetLocale() == "frFR"` (`Locales/enUS.lua`, `Locales/frFR.lua`)
- `## Notes-frFR` entry in the `.toc` for the French addon-list description
- Custom parchment icon (`Textures/icon.tga`) used for the addon list and the minimap button

### Changed
- All user-facing strings moved out of the UI code into the locale tables

---

## [1.0.0] — Initial release

### Added
- Per-character to-do list with three task frequencies: daily, weekly, monthly
- Automatic reset at 5:00 server time:
  - daily tasks reset every day,
  - weekly tasks reset every Wednesday,
  - monthly tasks reset on the 1st of each month
- Completion state derived from the last completion time versus the current reset boundary — tasks re-arm by themselves when a reset passes, no cleanup needed
- Admin panel (AceGUI) to add, rename, re-categorize and delete tasks, with a real "Add" button
- Parchment-style display window: draggable, position persisted, tasks grouped by frequency with a per-section reset countdown and checkboxes
- Minimap button (LibDBIcon) — left-click toggles the display, right-click opens the admin panel, tooltip shows remaining tasks per frequency
- Slash commands: `/wt` (toggle display) and `/wt config` (open admin panel)
- Embedded libraries: Ace3 (AceAddon, AceDB, AceConsole, AceEvent, AceGUI, AceConfig), LibDataBroker-1.1, LibDBIcon-1.0
