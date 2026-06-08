# AGENTS.md

## Project overview

**CCC** (`matthewgwang/CCC`) is described on GitHub as "ccc questions." At the current commit, the repository contains only `README.md` (`# CCC`). There is no application source code, dependency manifests, Docker configuration, CI workflows, or documented run/lint/test commands.

## Cursor Cloud specific instructions

### Current repository state

| Item | Status |
|------|--------|
| Application code | Not present |
| Package manifests (`package.json`, `requirements.txt`, etc.) | Not present |
| Docker / compose | Not present |
| Lint / test / build scripts | Not present |
| Runnable services | None |

### VM toolchain (available for future development)

The cloud VM includes common tooling that can be used once project files are added:

- **Node.js** v22.x with **npm**
- **Python** 3.12 with **pip**
- **Git**

Docker is not pre-installed in this environment unless added later.

### Services

No services are defined. There is nothing to start, stop, or health-check until application code and configuration are committed.

### Lint / test / build / run

No project-specific commands exist yet. After dependencies and scripts are added to the repo, document them here and in `README.md`. Until then, cloud agents should not assume a particular stack (Node, Python, etc.).

### Update script behavior

The VM update script is a no-op (`true`) because this repository has no dependencies to install on startup. When dependency files are added (for example `package.json` or `requirements.txt`), update the update script accordingly — e.g. `npm install` or `pip install -r requirements.txt`.
