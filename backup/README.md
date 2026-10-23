# NULLBREAK backup (2026-10-23)

Git-ignored project data from the old server, saved before shutdown.
Code and docs are in https://github.com/f1l1ph/Nullbreak (main @ 027b70c).

| Path here | Restore to (in the Nullbreak repo) | What it is |
|---|---|---|
| `data/surrogate/` | `data/surrogate/` | JAX surrogate params + training log |
| `data/t1_l2_prereg.json` | `data/t1_l2_prereg.json` | T1 L2 pre-registration |
| `data/t2_search/` | `data/t2_search/` | T2 search runs (family-*, boundary, s1d, ...) |
| `data/vc/` | `data/vc/` | VC persona reports |
| `claude-memory/` | `~/.claude/projects/-home-filip-nullbreak/memory/` | Claude memory (standing rules, lessons; `MEMORY.md` is the index) |
| `logs/autopilot-and-run-logs.tar.gz` | extract at repo root | autopilot + run logs |

## Restore
```
git clone git@github.com:f1l1ph/Nullbreak.git nullbreak && cd nullbreak
cp -r ../nullbreak-docs/backup/data/. data/
tar xzf ../nullbreak-docs/backup/logs/autopilot-and-run-logs.tar.gz
uv sync            # recreates .venv
# rebuild images from docker/*.Dockerfile (scuffem, octave-warpfactory, harness)
```
Cron entry (not stored here): `*/30 * * * * <repo>/scripts/t1_autopilot.sh`
