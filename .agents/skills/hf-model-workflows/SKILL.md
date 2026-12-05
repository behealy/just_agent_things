---
name: hf-model-workflows
description: Recipe-level workflows for the Hugging Face Hub with the `hf` CLI - inspecting what files a repo contains, downloading specific files or whole models efficiently, and reading model/dataset cards. Pairs with the `hf-cli` skill, which is the full command and flag reference.
---

# Hugging Face Hub workflows

Workflow recipes on top of the `hf` CLI. For the full command/flag reference, see the `hf-cli` skill (official, auto-generated from the installed CLI); run `hf <cmd> --help` for anything not covered here.

Prefer `hf download` over `wget`/`git clone` for Hub content: it deduplicates via a content-addressed cache, resumes large files, and handles private/gated repos with a token.

## Availability

`hf` may not be on PATH. Use `hf ...` if installed, otherwise `uvx hf ...` (runs the latest version without installing). Private/gated repos need `hf auth login` (or the `HF_TOKEN` env var).

## List what's in a repo

```bash
hf models ls <model_id> --tree -h -R   # preferred: full recursive tree with sizes
hf models ls <model_id>              # files in a model repo (top level only)
hf models ls <model_id> --revision <branch|tag|commit>
hf datasets ls <dataset_id> --tree -h -R
hf spaces ls <space_id> --tree -R
```

To list **all** files in a repo, combine `--tree -h -R` to view the whole file tree. Do this first when planning any later operation such as downloading: it gives a complete picture of what exists (subdirs included) and what each file weighs, so you can pick exact filenames, sane `--include`/`--exclude` patterns, and confirm the `--dry-run` total matches expectations. Without `-R` you only see the top level and may miss weights buried in subdirectories (e.g. `text_encoder/model.safetensors`); without `-h` sizes are hard to compare.

Without a repo ID, `hf models ls` / `hf datasets ls` list and search the Hub (`--search`, `--author`, `--pipeline-tag`, `--sort downloads`, `--limit`).

## Download files or models

```bash
hf download <model_id> <file>                 # one file (posix path for subdirs)
hf download <model_id> config.json tokenizer.json
hf download <model_id>                        # whole repo
hf download <model_id> --include "*.safetensors" --exclude "*.fp16.*"
# several files from the same repo in ONE call (multiple --include flags)
hf download <model_id> --include "subdir/a.gguf" --include "other/b.gguf"
hf download <dataset_id> --repo-type dataset
hf download <model_id> --revision <rev>
hf download <model_id> --local-dir ./my-model # git-like folder instead of cache
hf download <model_id> --dry-run              # preview files and sizes, download nothing
```

Work habits:

- **List first**: `hf models ls <model_id> --tree -h -R` gives the full file tree - pick exact filenames and include/exclude patterns from that instead of guessing.
- **Batch per repo, not per file**: to fetch several files from the same repo, use ONE `hf download` with multiple `--include` flags (each can be a glob like `"*.safetensors"` or an exact repo path like `"weights/00001-of-00002.gguf"`) instead of one call per file - one call fetches the repo snapshot once.
- **Dry-run second** for anything big - it lists files, sizes, and what's already cached.
- The **last line of output is the local path** of the file or snapshot dir; parse that when scripting (progress bars go to stderr).
- Default downloads go to `~/.cache/huggingface` and are content-addressed, so reruns only fetch what changed. Use `--local-dir` when the user expects files in a plain folder.
- For a single file to stdout (pipe into `jq` etc.), `hf cp <hf:// URI> -` works too.
- Slow connections can hit download timeouts; raise `HF_HUB_DOWNLOAD_TIMEOUT` (default 10s).

## Read model / dataset cards

```bash
hf models card <model_id>                  # full card (YAML frontmatter + markdown)
hf models card <model_id> --text           # body only
hf models card <model_id> --metadata --format json
hf datasets card <dataset_id>              # same flags
hf models info <model_id> --expand downloads,likes,tags   # only those properties
```

`--metadata --format json` is the fastest way to get a model's config/tags/architecture without reading the whole card. Use the plain card only when the prose matters.
