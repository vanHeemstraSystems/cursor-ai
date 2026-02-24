# AGENTS.md

## Cursor Cloud specific instructions

This is a Sphinx documentation project (not a runnable application). The only "service" is the built HTML documentation.

### Key commands

- **Install deps:** `pip install -r docs/requirements.txt`
- **Build docs:** `cd docs && make html` (output in `docs/build/html/`)
- **Serve locally:** `cd docs/build/html && python3 -m http.server 8080`

### Caveats

- `sphinx-build` installs to `~/.local/bin`; ensure `PATH` includes it (`export PATH="$HOME/.local/bin:$PATH"`) or builds via `make html` will fail.
- Template placeholder warnings (e.g. `PROJECT_NAME`, `PACKAGE_NAME`) during the build are expected and harmless — the repo is scaffolded from a template.
- No linter, test suite, or CI checks exist in this repo beyond the Sphinx build itself. Treat a successful `make html` as the primary validation step.
