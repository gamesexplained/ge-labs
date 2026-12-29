---
name: gamesexplained-bundle-workflow
description: Run Games Explained workflows in a Gemini cloud VM with pinned model confirmation, binary-safe staging, local verification, and Google Drive git-bundle delivery to GitHub Actions.
---

# Games Explained Gemini Bundle Workflow

Follow these steps when executing a Games Explained (`gamesexplained/gamesexplained`) run in a Gemini / Neon cloud VM.

## 1. Confirm the pinned model ID
- Start each GE run in a **fresh chat** with the target model selected in the picker (e.g., Gemini Neon → `gemini-4-neon`).
- Never guess the model ID—if the user has not explicitly stated which model is selected, ask them to confirm it before writing `game.json`.
- Record the confirmed stable API model ID in `game.json` rather than `unknown`.

## 2. Stage game binaries outside git
- **Never commit game binaries** (`.z80`, `.sna`, `.tzx`, `.tap`, etc.) or other copyrighted ROM/image files.
- Place or fetch binaries only inside `work/` (gitignored scratch storage) inside the cloud VM.
- On ZX Spectrum, prefer `.tzx`/`.tap` tape images over `.z80`/`.sna` snapshots so the loader can be rendered.

## 3. Work, verify, and commit locally
- Make changes on a branch matching `^(game|kit|site)/[a-z0-9._/-]+$` (never `main`/`master`).
- Run the repo's verification/build checks before bundling.
- Confirm `git status` is clean and no binaries or secrets are staged before creating the bundle.

## 4. Export a verified `git bundle`
- **New branch / first push:**
  ```sh
  git bundle create <stem>.bundle main..HEAD
  git bundle verify <stem>.bundle
  ```
- **Follow-up fix in the same chat (fast-forward only):**
  ```sh
  git bundle create <stem>__fix-1.bundle HEAD~1..HEAD
  git bundle verify <stem>__fix-1.bundle
  ```
- Name `<stem>` using `__` in place of `/` (e.g., `game__spectrum__nodes-of-yesod.bundle` → `game/spectrum/nodes-of-yesod`). Optional trailing `__fix-<label>` or timestamp is stripped automatically.
- Optionally pair with `<stem>.json` containing any subset of `branch`, `title`, and `body`.

## 5. Deliver via Google Drive `inbox/`
- Upload `<stem>.bundle` (and optional `<stem>.json`) to the contributor's configured Google Drive `inbox/` folder (`<GDRIVE_INBOX_FOLDER_ID>`).
- GitHub Actions (`ingest-bundle.yml` / `kit/scripts/ingest_bundle.py`) polls `inbox/`, verifies and fast-forward pushes the branch, opens or updates the PR, and moves files to `processed/` or `failed/`.
- Do **not** split large/multi-file/binary GE commits across inline GitHub MCP `push_files` calls. Use GitHub MCP only for reading PRs/issues, opening PRs, or tiny text-only edits.
