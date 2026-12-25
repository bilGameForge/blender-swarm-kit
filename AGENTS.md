# Agent instructions

> **Bootstrap first.** Before using Game Factory tools in any game, read the [Game Factory Handbook](https://github.com/bilGameForge/game-factory-handbook#readme) and its [agent instructions](https://github.com/bilGameForge/game-factory-handbook/blob/main/AGENTS.md). Use its catalog to select tools, then follow the local setup instructions.

## Local checks

The mesh tests require NumPy, SciPy and Pillow. Run `uv run --isolated --python 3.13 --with numpy --with scipy --with pillow python -m unittest discover -s tests -v` from the repository root. See README.md for the separate Blender session setup. Report interactive checks separately and use a disposable scene for manual tests.

Keep Blender communication in `blender_ipc/`, progress tracking in `gantt_tracker/`, mesh validation in `mesh_qa/` and browser rendering in `stl_viewer/`.
