# MAIR

MAIR is the canonical artifact contract for the BLT v1 stack.

It owns:
- typed artifact names and stable filenames
- deterministic IDs and content hashes
- manifest generation and validation
- the tracked cross-repo implementation plan

## Editable install
The supported local development path is:

```bash
python -m pip install -e '/Volumes/128/MAIR[dev]' -e '/Volumes/128/BLT[dev]'
```

That makes these CLIs available without `PYTHONPATH` hacks:
- `mair-validate`
- `mair-write-manifest`
- `blt-run-trace`
- `blt-fit-grouped-clt`
- `blt-run-analysis`

For the real Qwen replay backend, also install the BLT model extra or equivalent runtime deps:

```bash
python -m pip install -e '/Volumes/128/BLT[model]'
```

## Tools
- `tools/bootstrap_editable.sh`: installs MAIR and BLT editable for local cross-repo development

## Repo hygiene
- generated caches and local build outputs are disposable and should not be committed
- the standalone `/Volumes/128/BLT` repo and the nested `/Volumes/128/hybridTDA/BLT` repo are not auto-synced
- this cleanup pass does not settle the tracked `src/*.egg-info` policy in the standalone git repos

## Plan
- Source of truth: [`PLAN.md`](PLAN.md)
