# Development Guide for AI Agents

## Git
* Do not push to any git remote automatically. Commit locally by default; push only when the user explicitly asks for a push.

## Asking for sources you cannot reliably reproduce
Do **not** fabricate or guess complex low-level sources (for example, handwritten XML/config dumps, binary blobs, GPU shaders, or generated coefficient/lookup tables). If such a file is required, and you cannot reproduce it exactly, **ask the user to provide the file** — it is always acceptable to request it rather than invent a subtly wrong version.
*   When relying on a third-party source or ABI/format contract, confirm the exact symbol/format contract before using it; mismatched contracts produce silent, hard-to-debug failures.

## Writing and Grammar
*   **`e.g.,` / `i.e.,` always carry a trailing comma**: American style, enforced by the Grazie grammar check — a bare `e.g.`/`i.e.` without comma (or with a single period, `eg.`) is flagged. Template placeholders like `[e.g. ...]` are exempt.
*   Use American English spelling in prose (for example `afterward`, `antialiasing`, `handwritten`).

## Reports
If the user asks for a report, make it in the `tmp/` folder (at the repo root) as a Markdown file.

## Work Log
*   For non-trivial tasks, maintain a problem-specific Markdown work log (for example, `ISSUE_123_WORKLOG.md`) in `tmp/`.
*   Record important findings, attempted approaches, failures, decisions, and next steps. Read it before starting or resuming work, and do not repeat failed approaches unless new evidence justifies them.
*   Update the log after each major investigation step or milestone, so the current state can be recovered after interruption.
*   Work-log/audit identifiers ("#45", "D10", "R7") live ONLY in `tmp/` logs and commit messages — never in code, config, comments, or docs (`tmp/` is git-ignored, so such a reference points nowhere). Write the self-contained reason instead.
*   Committable files must never reference `tmp/` paths (incl. screenshots) or machine-specific identifiers (device serials, emulator names): describe them generically instead.

## Communication with the User
* Whenever the next step requires the user to act (e.g., rebooting, pressing physical keys, approving a prompt, running a `sudo` command, or attaching/providing a file), say so explicitly in your reply and do not leave the user waiting silently.
* Always call out hardware-side steps explicitly and separately: mounting/unmounting the EFI partition (e.g., `sudo diskutil mount disk0s1`), disconnecting/reconnecting power or the charger, plugging in headphones, and rebooting. State exactly what to do and whether a reboot is required before the change takes effect.
* If the user says they attached or sent something that is not visible in the conversation or workspace, tell them immediately that it did not arrive instead of assuming access.

## Tooling preferences
*   **Prefer IDE functions over shell commands** whenever one exists. Fall back to the terminal only when no IDE tool fits. Use the IDE's import optimization feature to remove unused imports, if possible.
*   **Temporary files go inside the project**, in a `tmp/` folder at the repo root (git-ignored), not in system temp directories. Clean it up when done.
*   Create commits without agent attribution footers (no "Created with ...", Co-authored-by, or similar trailers). Do not touch commit.gpgsign — PGP signing follows the repo config.

## Language
*   Use English internally and for all code, comments, documentation, logs, commit messages, and other project artifacts.
*   You can answer in English even if the question is in Hungarian.
