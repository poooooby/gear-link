# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

Gear Link: a temporary fork (`origin` poooooby/gear-link, `upstream` AverageConsumer/kanto-gear)
of Kanto Gear, a Lua companion-screen mod for Gen1Recomp covering Gen 1–3. The manifest name is
"Gear Link", but the mod ID, the `mod/kanto_gear/` folder and the `kanto_gear-<version>.zip`
asset name stay `kanto_gear`: other mods call `mod.find("kanto_gear")`, an import replaces an
installed Kanto Gear in place (`mods/<id>`), and the launcher's update check prefers an asset
named `<id>-<version>.zip`. Never change the ID. Fork additions: the battle extensions API
(`exports.battleUi`), the OmniUI battle-view pause, the Stellar type, and the kana Japanese catalog.

`DEVELOPMENT.md` is the canonical guide: project map, contracts to preserve, the store-module and
battle-extension interfaces, translations, packaging and release flow. Read the relevant section
before changing a subsystem; keep it updated when an interface changes.

## Commands

```powershell
python tools/check.py                                              # ROM-free static checks
python tools/test.py --config tools/test.local.json                # every suite on every edition it targets
python tools/test.py --config tools/test.local.json --only gen3_battle_extensions_test --edition emerald
python tools/package.py --sync-ignore                              # after adding/removing/renaming any test file
python tools/package.py                                            # builds dist/kanto_gear-<version>.zip from HEAD
python -m unittest discover -s tools -p ci_test.py; python tools/ci.py --output-dir diagnostics/ci-assets
```

- `tools/test.local.json` (Git-ignored) points at the local engine checkout `../gen1recomp` and
  its imported game caches. Which editions a suite runs on is decided by its name in
  `editions()` in `tools/test.py`; a new Gen 3 suite with a non-`gen3_` name must be added there.
- Suites that `require("tests.…")` or `require("src.…")` run inside the engine through
  `tools/test_loader.lua`. Others are pure LuaJIT and can be run directly from the repo root, e.g.
  `luajit mod/kanto_gear/tests/battle_extensions_test.lua`.
- On this Windows machine, SDK suites need `LUA_PATH='./?.lua;./?/init.lua;;'` (so the engine's
  `tests/modkit/init.lua` resolves) and a directory containing `zlib1.dll` on `PATH` (Gen 3 sprite
  caches are deflated). Without them they fail with "module 'tests.modkit' not found" or
  "no zlib backend", which are setup errors, not test failures.
- The current engine checkout is newer than upstream's pinned SDK, and some upstream suites already
  fail on it (e.g. Ruby/Sapphire presentation, pt-BR `WILD SHORT`, several `battle_modes_test`
  checks on Red/Crystal). Before blaming a change, compare failing checks against an unmodified run.
- `package.py` rejects uncommitted mod changes and requires a plain `X.Y.Z` manifest version.
  Logs and reports go under `diagnostics/`.

## Architecture

- **Entry and wiring.** `mod/kanto_gear/main.lua` is a factory. Its `install(name, ...)` loads each
  module with `mod:read` + `load`, and every module returns `function(deps...)`. Dependencies are
  passed explicitly and in order (no `require` between mod files). Shared mutable state lives in a
  few tables: `session` (game/battle state, `session.battle` snapshot, `dirty`), `displayRuntime`
  (cross-module runtime services and caches), `render` (graphics) and `THEME` (skin, fonts,
  translation).
- **Engine hooks.** Recomp hooks are wrapped in `runtime/hooks.lua` and `runtime/display_control.lua`
  (`core.update`, `render.hud`, `battle.bottom_ui_visible`, `battle.status_hud_visible`, …).
  OmniUI wraps the same visibility hooks; both honour a `false` from the other.
- **Per-generation adapters.** `adapters/gen1_2/` and `adapters/gen3/` project native game state
  into shared views. Gen 3 is bound on `game.ready` in `runtime/display_control.lua`.
  `adapters/gen3/presentation.lua` decides what the Gear "owns" (`panel`, `hud`, navigation,
  `screen:<id>`) and hides the matching native UI.
- **Battle pipeline.** `runtime/frame.lua` refreshes the battle snapshot about every 50 ms (Gen 3:
  `adapters/gen3/models/battle.lua`). Third-party providers are asked then
  (`runtime/battle_extensions.lua` `annotate`), never while drawing.
  `runtime/battle_models.lua` turns the snapshot into views; `ui/skins/battle.lua` (HGSS skins) and
  `runtime/battle_views.lua` (classic) draw them; `runtime/battle_touch.lua` hit-tests them.
  Shared rects such as `battleActionRect` live in `ui/base/core.lua`, so drawing and touch agree.
- **Exports for other mods.** `exports.modules` (Silph Store apps that take the whole screen) and
  `exports.battleUi` (battle extensions, api 1; `registerMoveScreen` lets a mod draw the HGSS move
  screen itself, protected, through `runtime/battle_views.lua`'s `moveScreen` table: feature-detect it).
  `battleUi.hosting()` is true while GEAR/FULL GEAR
  owns the battle panel; `battle_extensions.syncOmni()` pauses OmniUI's battle drawing then. The Gear
  never names a third-party mod in code; integrations live in the other mods
  (`../national_dex_gen3` = WoobleDex, `../max-raids` = Galar Rising).
- **UI.** Build the full UI through `ui/init.lua`. `ui/skins/` draw the Pokégear/C-Gear looks and
  `ui/pages/` own shared geometry. Check visual changes in both skins and in Light and Dark.

## Translations

Catalogs in `mod/kanto_gear/i18n/catalogs/` (de, es, fr, it, ja, pt-BR) are keyed by the English
text; `false` marks an untranslated entry that falls back to English. Adding a type ID means
updating every catalog (`TYPE|X` and `TYPE SHORT|X`), the type list in `tests/i18n_test.lua`, and
the type tables in `core/theme.lua`, `ui/skins/chrome.lua` and `ui/skins/case.lua`.

## Releases

- Only `mod/kanto_gear/` ships. `tools/package.py` builds from `git archive HEAD mod/kanto_gear`,
  puts the mod files at the ZIP root (`manifest.json` at the top, the shape the launcher's
  `LauncherMods.locateRoot` accepts) and leaves out dotfiles and every path listed in
  `.modkitignore`. It asserts no `tests/` file slips through.
- `.modkitignore` takes exact paths relative to the mod folder, one per line, with `#` comments.
  There are no globs or directory patterns (same rule as the engine's `tools/modkit.py`
  `mod_files`). Regenerate it with `--sync-ignore` whenever a test file is added, removed or
  renamed, and commit it. Never hand-edit it with a pattern.
- Release flow (upstream's, kept): a "Prepare release" commit bumps `manifest.json` `version` and
  adds `release-notes/vX.Y.Z.md` (from `.github/release-template.md`). Merge to `main` and wait for
  CI to pass, then push an annotated tag `vX.Y.Z` on that commit. `.github/workflows/release.yml`
  reruns CI and `tools/ci.py --tag` checks that the tag is `v` + the manifest version, sits on
  `origin/main` and has tracked notes. The build is made twice and must match byte for byte, and
  the publish job (only on `poooooby/gear-link`) attaches the ZIP, `.verification.json` and
  `.sha256`. Don't upload release assets by hand.
- The launcher's update check (`src/mods/ModUpdate.lua` in the engine) reads releases from the
  manifest's `github` repo, needs a semver tag, and prefers the asset `kanto_gear-<version>.zip`.

## Testing the real game

The engine's `../gen1recomp/mods/kanto_gear` junction points at the upstream clone
(`../kanto-gear`), not this repo; repoint it before testing Gear Link in game. LÖVE previews live
in `tools/*_preview/` (see DEVELOPMENT.md); automated fixtures don't replace on-device checks.
