# Repository Guidelines

## Architecture

`tppmru/status` runs Upptime through GitHub Actions and publishes the public status page at `tppmru.github.io/status/`. The source branch is `master`. GitHub Pages serves the root of `gh-pages`.

- `.upptimerc.yml` defines checks, Russian labels, and the Pages base path `/status`.
- `.github/workflows/status.yml` controls monitoring, history, and publishing. `.github/scripts/check_public_endpoints.py` checks the public frontend and backend without keys.
- Upptime generates `history/`, graphs, the marked status section in `README.md`, and the contents of `gh-pages`. Edit the source configuration to change generated output. See `docs/setup.md` for operator instructions.

## Monitoring contracts

Frontend checks the real Mini App HTML. Backend checks the OpenAPI document for `/api/statuses`. ServiceDesk On-Premise checks one synthetic request by HTTPS using the dedicated read-only token and the subject `TPPM-STATUS-PROBE`.

The monitoring job uses the `github-pages` environment and a GitHub App installation token. Keep `GH_APP_PRIVATE_KEY`, `SDP_PROBE_URL`, and `SDP_PROBE_TOKEN` in Actions Secrets. Accept the App Client ID through `GH_APP_ID` as a secret or variable. Keep the actual ServiceDesk URL, key, and response body out of public logs, commits, and incidents.

GitHub Actions schedules checks every five minutes. Verify actual delivery by filtering workflow runs for `event=schedule`. Scheduled checks use Upptime's update mode, which can retain the history timestamp when status stays the same. The current workflow rebuilds Pages on a manual run or a matching push. Check the active workflow before changing cadence or publication.

## Verification

Parse changed YAML and run `git diff --check`. Test expected and invalid response markers with fixtures. Run the public smoke script against production only when the task requires a live check. Verify publication and confirm that the ServiceDesk address remains a placeholder in public artifacts. Use scoped Conventional Commits with a Russian subject and body. Describe the result of the change in both, using a declarative subject.
