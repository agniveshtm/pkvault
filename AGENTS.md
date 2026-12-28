# AGENTS.md

Local CLI vault that stores API keys/secrets encrypted at rest and injects them into
commands at runtime. Threat model driver: secrets must never live in the clipboard
(Windows clipboard history, Win+V, persists them). The code is still the `uv init`
stub — only `src/pkvault/__init__.py` exists.

## Commands

- `uv sync` — create/refresh the venv. uv 0.14, Python 3.14 pinned in `.python-version`;
  don't invoke a system Python.
- `uv run pkvault` — run the CLI from source. Use `uv run ...` for anything Python so
  deps added to `pyproject.toml` are resolved.
- `uv add <pkg>` — the only way to add dependencies; commit `uv.lock` with `pyproject.toml`.
- No tests, linter, type checker, formatter, or CI config exists yet. Don't reference
  `pytest`/`ruff`/`pyright` commands as if they work; add and configure them first.

## Entrypoint and packaging

- `[project.scripts]` declares `pkvault = "pkvault:main"`, so the console entrypoint is
  `main()` in `src/pkvault/__init__.py`. Moving it to a submodule (e.g.
  `pkvault/cli.py`) requires updating `[project.scripts]` to `pkvault.cli:main` in the
  same change, or the installed script breaks.
- Build backend is `uv_build`, src layout: new modules must live under `src/pkvault/`
  to be packaged.
- Runtime deps are empty today; crypto is not chosen yet. Prefer a vetted AEAD library
  over hand-rolled primitives.

## Repo state

- No commits yet — all current files are staged on `main`.
- `README.md` is empty; the project purpose above is recorded only here.
- `.mimocode/` is local tool state and is gitignored — leave it alone.
- Dev environment is Windows + PowerShell; POSIX flags like `ls -la` fail here.
