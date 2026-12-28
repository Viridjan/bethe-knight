# Index

## Files

| Path | What it is |
|---|---|
| `INDEX.md` | This file: repo map and where to make common changes. |
| `project.godot` | Godot project settings. |
| `main.tscn` | Entry scene. |
| `scripts/` | Gameplay, UI and the level editor: `player.gd` movement, `world.gd` level, `entities.gd` objects, `editor.gd` editor, `game.gd` global state. |
| `worlds/` | Shipped levels (`story/`). |
| `data/` | Attack tables (CSV) and enemy profiles (JSON); see its README. |
| `assets/` | Sprites, themes, scenery, music, with their licenses. |
| `addons/` | `gdsion`: sound synthesis add-on. |
| `pixel-art/` | Artwork kept outside the runtime (deferred Ape phase two, dead skeleton). |
| `tests/` | Godot test scenes and runners. |
| `tools/` | World checks, exporters and generators. |
| `docs/` | Design and code documentation; start at `docs/README.md`. |
| `reports/` | Reports of past work; start at `reports/README.md`. |
| `TODO.md` | Open tasks, numbered. |
| `OPTIMIZATION_RESULTS.md` | Historical performance measurements. |
| `OPTIMIZATION_STRATEGY.md` | Optimization plan. |
| `gdd.txt` | Pointer to the old design log, merged into `reports/consolidated/`. |
| `export_presets.cfg` | Export settings (web build). |
| `gdlintrc` | GDScript lint settings. |
| `.github/` | `workflows/pages.yml`: web build and publishing on every push to `main`. |
| `.graphifyignore` | Folders Graphify skips. |
| `.lightrag.json` | Documents indexed for LightRAG. |
| `.gitignore` | Files git ignores. |
| `README.md` | What the game is, how to run it, controls. |
| `AGENTS.md` | Repository guidelines: structure, commands, style, tests. |
| `CLAUDE.md` | Rules for Claude Code sessions. |

## To change X, edit Y

| To change | Edit |
|---|---|
| Player movement | `scripts/player.gd` |
| Stamina, stress, adventure rules | `scripts/adventure.gd`; rules in `docs/NONMAP_SYSTEMS.md` |
| An object or enemy | `docs/ADDING_ENTITIES.md` first, then `scripts/entities.gd` |
| Attack values | `data/`; see `data/README.md` |
| A level | The in-game editor, files in `worlds/story/` |
| The level editor | `scripts/editor.gd` and the other `scripts/editor_*.gd` |
| Tests | `tests/test_runner.gd` (physics), `tests/smoke.gd` (screens) |
| Web build | `export_presets.cfg`, `.github/workflows/pages.yml` |
