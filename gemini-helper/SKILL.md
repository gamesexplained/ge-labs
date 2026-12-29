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
- **Never commit ROMs, disk/tape images, snapshots, or other game binaries** or copyrighted image files.
- Place or fetch binaries only inside `work/` (gitignored scratch storage) inside the cloud VM.
- Follow the main repository's `AGENTS.md` and system kit docs for platform-specific format rules.

## 3. Work, verify, and commit locally
- Make changes on a branch matching `^(game|kit|site)/[a-z0-9._/-]+$` (never `main`/`master`).
- Run the repo's verification/build checks before bundling.
- Confirm `git status` is clean and no binaries or secrets are staged before creating the bundle.

## 4. Export a verified `git bundle`
- **Important:** Always include `HEAD` in the bundle range (do **not** pass a bare branch ref without `HEAD`, since `ingest_bundle.py` fetches `HEAD`). Check the header with `git bundle list-heads` to confirm `HEAD` is present.
- **New branch / first push:**
  ```sh
  git bundle create <stem>.bundle main..HEAD
  git bundle verify <stem>.bundle
  git bundle list-heads <stem>.bundle
  ```
- **Follow-up fix in the same chat (fast-forward only):**
  ```sh
  git bundle create <stem>__fix-1.bundle HEAD~1..HEAD
  git bundle verify <stem>__fix-1.bundle
  git bundle list-heads <stem>__fix-1.bundle
  ```
- Name `<stem>` using `__` in place of `/` (e.g., `game__<system>__<slug>.bundle` → `game/<system>/<slug>`). Optional trailing `__fix-<label>` or timestamp is stripped automatically.
- Optionally pair with `<stem>.json` containing any subset of `branch`, `title`, and `body`.

## 5. Deliver via Google Drive `inbox/`
- Upload `<stem>.bundle` (and optional `<stem>.json`) to the contributor's configured Google Drive `inbox/` folder (`<GDRIVE_INBOX_FOLDER_ID>`).
- GitHub Actions (`ingest-bundle.yml` / `kit/scripts/ingest_bundle.py`) polls `inbox/`, verifies and fast-forward pushes the branch, opens or updates the PR, and moves files to `processed/` or `failed/`.
- Do **not** split large/multi-file/binary GE commits across inline GitHub MCP `push_files` calls. Use GitHub MCP only for reading PRs/issues, opening PRs, or tiny text-only edits.
