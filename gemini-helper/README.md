# gemini-helper

Setup guide and reusable skill for running Games Explained workflows with Gemini in a cloud VM and delivering verified commits via a Google Drive → GitHub Actions `git bundle` bridge.

- **Contributor setup guide:** this file (`gemini-helper/README.md`)
- **Reusable Gemini skill:** [`gemini-helper/SKILL.md`](SKILL.md) (loadable directly by Gemini / Neon runs)

## Why `git bundle` via Drive beats inline GitHub MCP pushes

For large, multi-file, or binary-adjacent GE runs, delivering commits as a single `git bundle` uploaded to Google Drive and ingested by GitHub Actions avoids the main failure modes of inline GitHub MCP `push_files`:

- **Payload limits:** Large commits with many generated files or embedded assets can exceed MCP request size limits and must be split manually.
- **Plain-text only:** Inline MCP file pushes cannot safely transport binary artifacts (e.g., PNGs, screenshots, or compressed assets).
- **Intermediate failing builds:** Splitting one logical commit across multiple `push_files` calls triggers premature, failing Vercel preview builds on half-finished trees.
- **Transcription corruption:** Re-emitting large files through tool arguments risks dropped lines, encoding drift, or subtle edits compared to pushing the exact verified local commit object.

Keep GitHub MCP for reading PRs/issues, opening PRs, and tiny text-only edits.

## Model pinning

Reproducible GE runs require recording the exact model ID in `game.json` rather than `unknown`.

- Start each GE run in a **fresh chat** with the target model selected in the picker (for example, Gemini Neon → `gemini-4-neon`).
- Do **not** launch a run from a DM thread or context where the model cannot be pinned.
- Because Gemini sessions do not expose the active model ID in the system prompt, **ask the contributor to confirm the selected model** at the start of the run if it was not already stated—never guess.

## One-time setup (Google Drive → GitHub Actions)

Reference implementation: [gamesexplained/gamesexplained#1435](https://github.com/gamesexplained/gamesexplained/pull/1435) (`kit/scripts/ingest_bundle.py` and `.github/workflows/ingest-bundle.yml`).

### 1. Create Google Drive folders

Create a parent folder in your Google Drive (e.g., `ge-bundles`) with three subfolders:

```text
ge-bundles/
├── inbox/      # <GDRIVE_INBOX_FOLDER_ID>
├── processed/  # <GDRIVE_PROCESSED_FOLDER_ID>
└── failed/     # <GDRIVE_FAILED_FOLDER_ID>
```

Copy the folder ID from each subfolder's URL (`https://drive.google.com/drive/folders/<FOLDER_ID>`).

### 2. Create a GCP service account

> **Tip:** You can have an agent (for example, Gemini in Chrome) walk through these console steps for you—just download the JSON key and paste it into GitHub Secrets yourself so credentials stay out of chat.

1. In Google Cloud Console, enable the **Google Drive API** on a project.
2. Create a service account (no project-level IAM roles are required).
3. Create and download a **JSON key** for that service account.
4. Share the parent `ge-bundles/` Drive folder with the service account's `client_email` as **Editor** (permissions inherit to `inbox/`, `processed/`, and `failed/`).

### 3. Add the GitHub repository secrets

In your target repository (**Settings → Secrets and variables → Actions**), add:

- **`GDRIVE_BUNDLE_SA_JSON`** — paste the entire JSON file containing the whole object.
- **`BUNDLE_INGEST_TOKEN`** — create a repo-scoped fine-grained Personal Access Token (e.g., named `bundle-ingest`) with **Contents: Read and write** and **Pull requests: Read and write** (leave **Workflows** off).
  - *Why:* Pushes made with the default `GITHUB_TOKEN` do not trigger downstream `pull_request` CI workflows, and `gh pr create` fails unless "Allow GitHub Actions to create and approve pull requests" is enabled.

### 4. Add the ingestion workflow

Add `.github/workflows/ingest-bundle.yml` alongside `kit/scripts/ingest_bundle.py` (from [PR #1435](https://github.com/gamesexplained/gamesexplained/pull/1435)), replacing the three placeholder folder IDs below with your Drive subfolder IDs from step 1.

> **Note:** Workflow edits under `.github/workflows/` must be committed directly (for example, via the GitHub web UI or a local push), not via a `GITHUB_TOKEN`-pushed bundle.

```yaml
name: ingest-bundle
on:
  schedule:
    - cron: "*/10 * * * *" # Use "0 * * * *" (hourly) on private repos to save Actions minutes
  workflow_dispatch:

permissions:
  contents: write
  pull-requests: write

concurrency:
  group: ingest-bundle
  cancel-in-progress: false

jobs:
  ingest:
    runs-on: ubuntu-latest
    steps:
      - name: Check Google Drive service account secret
        id: check_secret
        env:
          GDRIVE_BUNDLE_SA_JSON: ${{ secrets.GDRIVE_BUNDLE_SA_JSON }}
        run: |
          if [ -z "${GDRIVE_BUNDLE_SA_JSON}" ]; then
            echo "::notice::GDRIVE_BUNDLE_SA_JSON secret is not configured yet; skipping bundle ingestion."
            echo "configured=false" >> "$GITHUB_OUTPUT"
          else
            echo "configured=true" >> "$GITHUB_OUTPUT"
          fi

      - uses: actions/checkout@v4
        if: steps.check_secret.outputs.configured == 'true'
        with:
          fetch-depth: 0
          token: ${{ secrets.BUNDLE_INGEST_TOKEN || github.token }}

      - uses: actions/setup-python@v5
        if: steps.check_secret.outputs.configured == 'true'
        with:
          python-version: "3.12"

      - name: Install Google Drive API dependencies
        if: steps.check_secret.outputs.configured == 'true'
        run: python3 -m pip install --quiet google-api-python-client google-auth

      - name: Ingest git bundles from Google Drive
        if: steps.check_secret.outputs.configured == 'true'
        env:
          GH_TOKEN: ${{ secrets.BUNDLE_INGEST_TOKEN || github.token }}
          GDRIVE_BUNDLE_SA_JSON: ${{ secrets.GDRIVE_BUNDLE_SA_JSON }}
          GDRIVE_INBOX_FOLDER_ID: '<GDRIVE_INBOX_FOLDER_ID>'
          GDRIVE_PROCESSED_FOLDER_ID: '<GDRIVE_PROCESSED_FOLDER_ID>'
          GDRIVE_FAILED_FOLDER_ID: '<GDRIVE_FAILED_FOLDER_ID>'
          BASE_BRANCH: main
        run: python3 kit/scripts/ingest_bundle.py
```

### Cost awareness

- **Google Drive API:** Free within standard quota for polling a small inbox folder.
- **GitHub Actions:** Free for **public** repositories. On a **private** repository, polling every 10 minutes consumes ~4,320 minutes/month (1 min × 6 × 24 × 30)—bump the cron schedule to hourly (`0 * * * *`) or rely on `workflow_dispatch` to stay within free-tier minutes.

## Filename and sidecar convention

Upload `<stem>.bundle` to `inbox/` (processed oldest-first by `createdTime`), optionally paired with `<stem>.json`:

- **Optional sidecar `<stem>.json`:** Any subset of `branch`, `title`, and `body`:
  ```json
  {
    "branch": "game/<system>/<slug>",
    "title": "Add <Game Title> (<System>)",
    "body": "Summary of analysis, assets, and verification checks."
  }
  ```
- **Branch derivation (when `branch` is omitted from sidecar):**
  1. One trailing suffix matching `__(?:fix-[a-z0-9-]+|\d{8}[T-]?\d{4,6}Z?|\d{10,14})$` (case-insensitive) is stripped.
  2. Remaining `__` sequences are converted to `/`.
  - Example: `game__<system>__<slug>.bundle` → `game/<system>/<slug>`
  - Example: `game__<system>__<slug>__fix-1.bundle` → `game/<system>/<slug>`
- **Branch allowlist & safety:** Target branches must match `^(game|kit|site)/[a-z0-9._/-]+$` and may never target `main`/`master` or contain `..`, `//`, or a trailing `/`.
- **Push behavior:** Strictly fast-forward (never `--force`). If an open PR already exists for the target branch, it is reused; otherwise a new PR against `main` is opened. Processed files move to `processed/` on success or `failed/` on error.

## Iterative PR workflow

- **`HEAD` ref requirement:** Always bundle using `HEAD` (e.g., `git bundle create <file>.bundle main..HEAD` or `HEAD~1..HEAD`). Do **not** pass a bare branch ref without `HEAD`, because `ingest_bundle.py` fetches `HEAD`. Verify the bundle header contains `HEAD` before uploading:
  ```sh
  git bundle verify <file>.bundle
  git bundle list-heads <file>.bundle
  ```
- **Fixes in the same chat / VM:** Export an incremental bundle (`git bundle create <stem>__fix-1.bundle HEAD~1..HEAD`) and upload it to `inbox/`. Because the ingestion workflow pushes fast-forward only, the new commit must build on the current remote branch tip.
- **Tiny text-only edits:** Direct GitHub MCP edits are fine for small single-file typo or doc tweaks.
- **Continuing in a fresh chat:** Pull or fetch the current remote branch tip first (or re-export from the updated base) before creating the next commit and bundle.

## Game binary rules

- **Never commit ROMs, disk images, tape images, snapshots, or other game binaries** to git. Keep them only inside `work/` (or another gitignored scratch directory) in the cloud VM.
- Defer to the main repository's `AGENTS.md` and system kit docs for platform-specific format rules and sourcing guidelines.
