# Agent instructions

> **Bootstrap first.** Before using Game Factory tools in any game, read the [Game Factory Handbook](https://github.com/bilGameForge/game-factory-handbook#readme) and its [agent instructions](https://github.com/bilGameForge/game-factory-handbook/blob/main/AGENTS.md). Use its catalog to select tools, then follow the local setup instructions.

<!-- game-skills:start -->
## Game skills: everything stays coordinated

This applies to people and AI agents alike. Skills for this game factory live in [game-skills](https://github.com/bilGameForge/game-skills). Planned skills: `blender-live-session` and `mesh-and-print-qa`.

When you change a command, flag, format, paid behaviour or workflow here, update the skills that describe it in [game-skills](https://github.com/bilGameForge/game-skills) and this repo's [handbook](https://github.com/bilGameForge/game-factory-handbook) page in the same working session. If you cannot, write "game-skills update needed" or "Handbook update needed" in your pull request or checkpoint.

Check the [skill catalog](https://github.com/bilGameForge/game-skills/blob/HEAD/docs/CATALOG.md) before writing a new skill. New game skills go in game-skills, not here.
<!-- game-skills:end -->

## Local checks

The mesh tests require NumPy, SciPy and Pillow. Run `uv run --isolated --python 3.13 --with numpy --with scipy --with pillow python -m unittest discover -s tests -v` from the repository root. See README.md for the separate Blender session setup. Report interactive checks separately and use a disposable scene for manual tests.

Keep Blender communication in `blender_ipc/`, progress tracking in `gantt_tracker/`, mesh validation in `mesh_qa/` and browser rendering in `stl_viewer/`.
