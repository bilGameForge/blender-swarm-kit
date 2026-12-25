<!-- game-factory-handbook:start -->
## Game toolchain

Use the [handbook bootstrap](https://github.com/bsommers/game-factory-handbook/tree/HEAD/bootstrap) to find related tools.
From the workspace containing both checkouts, run
`python3 game-factory-handbook/bootstrap/bootstrap.py status --repo blender-swarm-kit`.
Run the commands below inside `blender-swarm-kit`. Preserve local project instructions.

### Inspect optional 3D assets

Use this kit for model review or rendered references before bringing assets into a game. A sprite-only game can skip Blender. Inspect the client from this checkout with `python3 blender_ipc/ipc_client.py --help`.

For interactive review, follow the README's Blender 5.0+ GUI setup. Set `PROJECT` to the same absolute directory used for the bridge's `--root`, then check the connection.

```sh
python3 blender_ipc/ipc_client.py --ipc-dir "$PROJECT/work/blender_ipc" --ping
```

Agents should confirm the active project and inspect any script before sending it to the live Blender session. Keep source meshes intact and review a snapshot before copying approved exports to the game.
<!-- game-factory-handbook:end -->
