# Email on Acid pre-send testing

Setup:
1. Copy `.env.example` to `.env` (git-ignored) and add your API key and account password. The password is the one set in the Email on Acid web portal.
2. `./eoa auth` from the repo root to verify credentials.
3. `./eoa clients` to list client IDs, then optionally set `EOA_CLIENTS` in `.env` (comma-separated group names and/or client IDs).

By default every run covers all Gmail, Apple (Apple Mail and iPhone), Outlook (desktop, web, Microsoft 365 and the iPhone app) and Yahoo clients, light and dark mode. The groups are `gmail`, `apple`, `outlook` and `yahoo`; use `--clients outlook` to limit a run to one group.

Run a test (from the repo root):

    ./eoa DTL-26-026                          # every email with that exact job code (all variants)
    ./eoa DTL-26-026-Black-Friday-Sale        # job code plus project name
    ./eoa DTL-26-026-Black-Friday-Sale/resend # one variant
    ./eoa DTL-26-026 --list                   # show matches, run no tests
    ./eoa 2026/CBV/some-email.html            # one exact file

The `./eoa` wrapper resolves the exact job code: year folder (`20YY`, from the YY in the code), then park folder (CBV, CBB, CBC, DTL, TTA, TTH), then entries whose name starts with that job code (and the project name, if given). Loose fragments such as `026` are rejected. It then calls `workflow-automations/email-on-acid/eoa.mjs test` for each match, and each match counts as a separate test. Job codes are not always unique (DTL-26-026 is also used by a Coke Promo file), so add the project name or run `--list` first.

Other commands: `./eoa auth`, `./eoa clients`.

Flags (pass after the fragment): `--clients gmail,outlook` (groups or client IDs), `--image-blocking`, `--sandbox` (no real tests, uses sandbox credentials).

Tests are named from the filename, e.g. `CBV-26-078-Costume-Contest-Results-Winner-Oct26.html` becomes "Costume Contest Results - CBV - Winner". Override with `--name "..."`.

Output goes to `.eoa-results/<email-name>/` (report.md plus one PNG per client). The exit code is 2 if any client bounced.

Test limit: run at most 3 tests per email before stopping to review. Batch fixes between runs instead of retesting after every tweak.

Run tests one email at a time (or sequentially): several in parallel can trip the API rate limit (429) while downloading results. If that happens the tests still exist; re-download without creating a new test using `node workflow-automations/email-on-acid/eoa.mjs fetch <test-id> <email.html>` (the test ID is in the run output).
