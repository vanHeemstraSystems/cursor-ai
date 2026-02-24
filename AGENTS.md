# AGENTS.md

## Cursor Cloud specific instructions

This is a **documentation-only** repository (Cursor AI knowledge base). There is no runnable application code, no backend, and no automated test suite.

### Single service: Sphinx documentation

- **Dependencies**: `pip install -r docs/requirements.txt` (sphinx 7.1.2, sphinx-rtd-theme 1.3.0rc1)
- **Build**: `cd docs && make html` — output goes to `docs/build/html/`
- **Serve locally**: `python3 -m http.server 8080` from `docs/build/html/`
- **Lint/check**: `sphinx-build -b linkcheck docs/source docs/build/linkcheck`

### Caveats

- Build warnings about `PROJECT_NAME` / `PACKAGE_NAME` are expected — they are template placeholders in the repository, not bugs.
- The `pyproject.toml` is a placeholder and not used for building; Sphinx deps live in `docs/requirements.txt`.
- Sphinx binaries install to `~/.local/bin`; ensure `PATH` includes that directory (`export PATH="$HOME/.local/bin:$PATH"`).
