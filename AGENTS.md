# AGENTS.md

## Project overview

This repository (`html`) is currently a **skeleton project**. The only tracked file besides this document is `.gitignore`, which ignores CUDA build artifacts (`*.ptx`, `*.cubin`, `*.fatbin`, etc.). There is no application source, package manifest, test suite, or lint configuration yet.

## Cursor Cloud specific instructions

### Repository state

- **No install step is required** until dependencies are added (no `package.json`, `requirements.txt`, Makefile, or Docker Compose).
- **No services must run** for end-to-end testing until application code exists.
- **Lint and tests**: not configured; nothing to run until tooling is added.

### Available VM tooling

| Tool | Version (verified) | Notes |
|------|-------------------|-------|
| Node.js | v22.x | via nvm (`/home/ubuntu/.nvm`) |
| npm | 10.x | bundled with Node |
| Python | 3.12 | system `python3` |
| Git | present | remote: `origin/main` |

CUDA (`nvcc`, `nvidia-smi`) and Docker are **not** available on the default Cloud Agent VM.

### Serving static HTML (when added)

Once HTML or other static assets exist in the repo root (or a `public/` directory), serve them locally with:

```bash
python3 -m http.server 8080
```

Then open `http://127.0.0.1:8080/` in the browser or verify with `curl http://127.0.0.1:8080/`.

Use a tmux session for long-running dev servers (see Cloud Agent shell guidelines).

### When the project grows

Update this section when the repo gains real structure. Typical next steps:

1. Add HTML/CSS/JS (or a framework scaffold).
2. Add `package.json` with dev/lint/test scripts if using Node tooling.
3. Update the VM **update script** (via `.cursor/environment.json` or SetupVmEnvironment) to run the appropriate install command (e.g. `npm install`).
4. Document required services here (static server only vs. API + database, etc.).
