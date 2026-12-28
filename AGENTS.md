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
- `uv add <pkg>` / `uv add --dev <pkg>` — the only way to add dependencies; commit
  `uv.lock` alongside `pyproject.toml`.
- `uv run ruff check .` and `uv run ruff format .` — lint/format. ruff is configured
  entirely by defaults: there is no `[tool.ruff]` block, so don't cite rules that
  aren't in `pyproject.toml`.
- `uv run pytest` — no test suite exists yet (no `tests/` dir, no `[tool.pytest]`
  block), so the run exits 5 with "no tests ran". Treat that as "not written yet",
  not a broken setup.
- No type checker is installed (`mypy`/`pyright`/`ty` are absent) and there is no CI
  workflow. Don't add type-check commands to instructions without installing one.

## Dependencies

Runtime (`[project].dependencies`): `cryptography` for AEAD + key derivation (Argon2id),
`click` for the CLI, `questionary` for interactive prompts. Keep new additions on the
stdlib side — the repo intentionally has no `python-dotenv`, `pyperclip`, or `keyring`.
Dev (`[dependency-groups].dev`): `pytest`, `ruff`, `pyinstaller`.

- Don't hand-roll crypto or reach for stdlib hashes for key derivation; `cryptography`
  is already a dep, use it.
- Don't store secrets in `.env` files or write them to the clipboard, even via a new dep.
  Injection means passing them through `env=` of a subprocess, which needs no library.
- `pyinstaller` is installed but nothing is configured for it yet; there is no spec file
  or build script.

## Entrypoint and packaging

- `[project.scripts]` declares `pkvault = "pkvault:main"`, so the console entrypoint is
  `main()` in `src/pkvault/__init__.py`. Moving it to a submodule (e.g.
  `pkvault/cli.py`) requires updating `[project.scripts]` to `pkvault.cli:main` in the
  same change, or the installed script breaks.
- Build backend is `uv_build`, src layout: new modules must live under `src/pkvault/`
  to be packaged.

## Repo state

- No commits yet — files are staged on `main`, with `pyproject.toml` and `uv.lock`
  modified since staging.
- `README.md` is empty; the project purpose above is recorded only here.
- `.mimocode/` is local tool state and is gitignored — leave it alone.
- Dev environment is Windows + PowerShell; POSIX flags like `ls -la` fail here.
