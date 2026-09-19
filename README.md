# chess-neural-engine

Training telemetry from a self-play chess reinforcement-learning run: win/loss/draw counts, Elo estimate, and exploration epsilon over time, snapshotted periodically to its own numbered backup.

Note: this repo currently holds only the stats snapshots, not the engine's own source code.

## Contents

- `live_stats.json` — the current run's live stats
- `backup_*/stats.json` — periodic snapshots, named `backup_<elo-or-step>_<timestamp>`
