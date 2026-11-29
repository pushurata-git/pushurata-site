# Workspace Agent Rules

## Keep Chat Responses Brief — Use Artifacts for Long Output

- Any response longer than a few sentences (roughly 3–4 sentences) MUST be written to a user-facing markdown artifact (`UserFacing: true`) rather than pasted inline into the chat message.
- This includes implementation plans, architecture explanations, comparisons, reports, multi-section walkthroughs, and long lists.
- Keep the direct chat message to 1–3 concise sentences that point to the artifact and surface only key questions or decisions requiring user input. Do not re-summarize the artifact inline.
- Short direct replies (1–3 sentences, quick confirmations, brief clarifying questions) should stay inline in chat.

## Git & Branching Workflow

- **Keep `main` always green:** Treat `main` as always buildable and releasable. Do not commit directly to `main`; create a short-lived topic branch from up-to-date `main` for each change (commit directly to `main` only if explicitly requested).
- **Branch naming:** Use `<type>/<short-kebab-topic>` (`feat/`, `fix/`, `refactor/`, `perf/`, `docs/`, `build/`, `chore/`), e.g., `feat/corpse-run`, `fix/spitter-uv`.
- **Sync, merge, and clean up:** Keep branches small and focused. Rebase local/unshared branches onto latest `main` (fetching `origin/main` first when a remote is configured) for a clean linear history; never rebase or amend commits already pushed to `main` or a shared branch. Merge only after checks pass, then delete the merged branch (`git branch -d`).
- **Commit proactively as you go (no unrequested pushes):** After verification passes, commit every completed logical change atomically on its topic branch without waiting to be asked — and once the task/milestone is complete and green, rebase/merge it into `main` and delete the topic branch (`git branch -d`). Still never push to a remote unless explicitly asked.
- **Preserve existing work:** Inspect `git status` before editing or staging. Never discard, overwrite, or sweep unrelated dirty files into a commit; ask if ownership is ambiguous.
- **No destructive Git without explicit approval:** Never run `git reset --hard`, `git clean -f`, `git checkout -- <path>`, `git restore` on uncommitted edits, `git branch -D`, `git stash drop`, or `git push --force` unless explicitly instructed. If explicitly asked to force-push a personal branch, use `--force-with-lease`.
- **Explicit staging & pre-commit audit:** Never run blind `git add -A` or `git add .`. Stage explicit paths (`git add <paths>`) after reviewing `git status` and `git diff --staged` to catch secrets, temp/build junk, debug logs, or stale generated assets.
- **Atomic Conventional Commits:** One logical change per commit. Format: `<type>(<scope>): <imperative summary>` (≤72 chars; `feat`, `fix`, `refactor`, `perf`, `docs`, `build`, `test`, `chore`). Add a brief body explaining *why* when non-trivial.
- **No bypassing gates or interactive prompts:** Never pass `--no-verify` / `-n`. Use non-interactive flags (`-m`, no `-p`/`-i`) and prefer `git switch` / `git restore` over `git checkout`.
- **Repository Git identity:** Commits in this repository must use repo-local identity `pushurata-git <git@pushurata.com>` (configured in `.git/config`, alongside repo-local `core.sshCommand` pointing to the dedicated `pushurata` SSH key with `IdentitiesOnly=yes`); verify `git config user.name` and `git config user.email` before committing.

## General Discipline

- **Verify before claiming done:** Run the relevant build, test, and integrity checks after the final edit and report exact commands and observed results. Never claim checks pass without running them.
- **Tightly scoped diffs:** Avoid drive-by reformatting, renames, or unrelated refactors in the same branch/commit. Remove stray debug logs and temp files before finishing.
- **Source of truth over generated files:** Never hand-edit generated or cooked artifacts; edit the source, re-run the generator, and verify outputs match.
- **Keep contracts & progress docs aligned as you go:** Update living docs in the same change/commit as work lands — checking off completed milestone checkboxes, recording commit hashes/status changes, preserving Markdown-generated (`1.`) numbering, and keeping specs synced whenever behavior, file formats, or build workflows change.