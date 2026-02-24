## Cursor Cloud specific instructions

This is a **documentation-only** repository (knowledge base about Cursor AI). There is no application source code, no backend/frontend services, and no databases.

### Sphinx Documentation (the only buildable artifact)

- **Build:** `cd docs && make html` — outputs to `docs/build/html/`
- **Dependencies:** `pip install -r docs/requirements.txt` (sphinx 7.1.2 + sphinx-rtd-theme)
- **Serve locally:** `cd docs/build/html && python3 -m http.server 8080`
- Build warnings about `PROJECT_NAME` / `PACKAGE_NAME` modules are expected — this repo uses Sphinx template placeholders that were never replaced.

### Notes

- There are no lint tools, test suites, or CI checks beyond GitHub Actions for auto-translating README/docs.
- `pyproject.toml` is a placeholder (`name = "YOUR_PROJECT_NAME"`) and not a real Python project.
- `sphinx-build` installs to `~/.local/bin`; ensure that directory is on `PATH`.
- Commit messages must follow [Semantic Commit Messages](https://gist.github.com/wvanheemstra/376206ed6fcadadbd451a1e277151cb9) per `.github/CONTRIBUTING.md`.
