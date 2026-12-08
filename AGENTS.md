# AGENTS.md

Personal repo of local-LLM serving configs and agent harness glue. No build system, no tests, no CI — the "code" is shell scripts, docker-compose files, INI presets, and one stdlib-only Python script. Verify changes by reading and (where possible) dry-running, not by running a test suite.

## Layout

- `serving/backends/llama/` — llama.cpp backend launcher
  - `start.sh` runs `builds/<build>/llama-server` on port **1143** (`./start.sh list-builds`, `./start.sh --build NAME`).
  - Config selection is host-driven: on Linux it loads `model_configs/$(hostname).ini` (e.g. `rippie.ini`); on macOS it picks by Apple chip (`m4Pro_24g.ini`, `m2Max_32g.ini`). On `rippie` the default build is `llama-rocm-b12973`.
  - `.ini` presets use `--models-preset`; model paths in them are host-specific (`./serving/models/...` relative to repo root on rippie, absolute `/Users/...` on the Mac). Add a new machine by adding `model_configs/<hostname>.ini`.
  - rippie runs `--models-max 1` on purpose (2×32 GB ROCm cards; the router default of 4 resident models is a guaranteed OOM). Don't "fix" this.
- `serving/backends/radiance/compose/` — one docker-compose file per model (radiance = AMD-GPU inference server). All `extends:` `common.yaml`; run one model at a time (each takes both GPUs and port **8000**):
  - `docker compose -f <model>.yaml up -d` / `logs -f` / `down` (from inside `compose/`).
  - Requires `.env` beside the compose files (copy `.env.example`; several vars are `:?`-required).
- `serving/backends/radiance_v2/compose/` — newer multi-model fleet config: `tp2.yaml` (container) + `tp2.radiance.yaml` (server config listing all models). Validate without serving: `RADIANCE_API_KEY=x radiance --config tp2.radiance.yaml --check`.
- `harnesses/generate-model-configs.py` — syncs models from a running llama-server's `/v1/models` into `~/.pi/agent/models.json` and `~/.config/opencode/opencode.json`. Stdlib Python 3, no deps. Run `python3 harnesses/generate-model-configs.py --dry-run` to preview; default server `http://127.0.0.1:1143`. Spec in `generate-model-configs-SPEC.md`. `harnesses/pi/` and `harnesses/opencode/` are empty placeholders.
- `.agents/skills/` — cross-agent skills (`agent-model-config`, `hf-model-workflows`).
- `download-radiance-2.sh` — pulls `.rad` model files (~149 GB total) into `serving/models/radiance/` via `hf`, falling back to `uvx hf`.

## Gitignored — do not stage

`serving/models/` (multi-GB weights), `serving/backends/*/builds` (prebuilt binaries), `serving/backends/*/src`, `.env` (anywhere), `*.log` (there are large runtime logs at the root and in `compose/`), `.agents/pi/`.

The `src/` folders are **read-only reference copies** of upstream source, not tracked code and not build inputs: `backends/llama/src` is a full llama.cpp git clone, `backends/radiance/src` an unpacked radiance tree (no `.git`). Possible future conversion to submodules; until then never edit, build in, or try to commit them.

## Gotchas

- **Port 1143 is forced on the CLI.** `start.sh` hardcodes `LLAMA_PORT=1143` (line 7) and passes `--port "$LLAMA_PORT"`, which overrides any `port` key in the preset ini (`m2Max_32g.ini` says `port = 4321` and is ignored).
- **macOS preset selection is a hardcoded chip map** (via `system_profiler`): M4 Pro → `m4Pro_24g.ini`, M1 Pro → `m1Pro_32g.ini`, M2 Max → `m2Max_32g.ini`. Any other chip errors out — add a case rather than renaming presets. Note `m1Pro_32g.ini` is **not committed**, so an M1 Pro machine fails with "config file not found" until someone adds it.
- **Launch llama serving from the repo root**: `rippie.ini` uses `./serving/models/...` paths, relative to the repo root.
- **`generate-model-configs.py` specifics**: server `http://127.0.0.1:1143`, api key `llama`. Writes provider `riprouter` into `~/.pi/agent/models.json` and provider `llama.cpp` into `~/.config/opencode/opencode.json`, merging with existing files (other providers/keys preserved) and backing up originals to `.bak`. `generate-model-configs-SPEC.md` shows an older port 8080 — the script is the source of truth.
- **No test/lint/typecheck exists.** Verify with `--dry-run` on the script, `python3 -m json.tool` on generated configs, and `bash -n` on shell scripts.

## Secrets & conventions

- `serving/backends/radiance/compose/.env` holds `RADIANCE_API_KEY` — never commit or echo it.
- Commit messages: short, lowercase, imperative (see `git log`).
