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

<!-- game-factory-handbook:start -->
## Game toolchain

Use the [handbook bootstrap](https://github.com/bilGameForge/game-factory-handbook/tree/docs/game-bootstrap/bootstrap) to find related tools.
From the workspace containing both checkouts, run
`node game-factory-handbook/scripts/bootstrap.mjs status --repo blender-swarm-kit`.
Run the commands below inside `blender-swarm-kit`. Preserve local project instructions.

### Inspect optional 3D assets

Use this kit for model review or rendered references before bringing assets into a game. A sprite-only game can skip Blender. Inspect the client from this checkout with `python3 blender_ipc/ipc_client.py --help`.

For interactive review, follow the README's Blender 5.0+ GUI setup. Set `PROJECT` to the same absolute directory used for the bridge's `--root`, then check the connection.

```sh
python3 blender_ipc/ipc_client.py --ipc-dir "$PROJECT/work/blender_ipc" --ping
```

Agents should confirm the active project and inspect any script before sending it to the live Blender session. Keep source meshes intact and review a snapshot before copying approved exports to the game.
<!-- game-factory-handbook:end -->
