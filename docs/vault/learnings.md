# Learnings

Reusable, general-purpose knowledge gained while building the system (a library gotcha, a performance insight, a Supabase/Redis quirk) that isn't tied to one specific feature or bug — written so a future contributor solving a similar problem can find it. See `docs/engineering-standards.md` Section 25.

---

### 2026-07-22 — This dev machine's Application Control policy blocks some compiled Python binaries

While setting up the backend `uv` environment, several unrelated-looking failures turned out to share one root cause: a Windows Application Control policy on this machine (os error 4551) blocking execution of certain compiled/unsigned binaries.

- `uv`'s own downloaded standalone Python 3.12 build was blocked outright. **Workaround:** install Python 3.12 via `winget install --id=Python.Python.3.12` instead (lands in a trusted location) and point `uv sync --python <path>` at it.
- `mypy`'s prebuilt wheel ships a compiled `mypyc` extension, which was blocked even via `python -m mypy`. **Workaround:** `uv sync --no-binary-package mypy --reinstall-package mypy` forces a pure-Python build with no compiled extension.
- `pytest`'s generated `.exe` console-script launcher was blocked specifically (reinstalling didn't help), while `mypy`'s and `ruff`'s launchers were not. **Workaround:** invoke it as `uv run python -m pytest` instead of `uv run pytest`.
- `ruff` was unaffected (it ships a single native Rust binary, not a Python-launcher-wrapped extension).

This is a local-machine security policy quirk, not a project configuration problem — GitHub-hosted CI runners are unaffected. Worth checking for on any new contributor machine with similar lockdown policies.

### 2026-07-22 — `pnpm --dir <dir> exec` breaks file-path arguments in pre-commit hooks

Pre-commit passes file paths relative to the repo root (e.g., `frontend/foo.ts`). The first `.pre-commit-config.yaml` draft called `pnpm --dir frontend exec eslint --fix frontend/foo.ts` — but `--dir` changes the subprocess's working directory to `frontend/` *before* the file argument is appended, so ESLint looked for `frontend/frontend/foo.ts` and failed with "no files matching pattern." Switching to a direct, cwd-independent invocation (`node frontend/node_modules/eslint/bin/eslint.js --fix`) fixed it and is also more cross-platform-portable than referencing `.bin/eslint` (which resolves to a POSIX shell script on some platforms and a `.CMD` shim on Windows — neither of which Python's subprocess spawner can execute directly without a shell).
