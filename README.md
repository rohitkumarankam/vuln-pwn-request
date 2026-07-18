# billing-widget  ·  Demo 1: `pull_request_target` pwn request

> [!CAUTION]
> Intentionally vulnerable. Throwaway org only. Fake `DEPLOY_TOKEN`. See `/attacker` for the exploit.

A tiny "open-source" package whose CI builds pull requests. It demonstrates the single most
common critical GitHub Actions misconfiguration — and GitHub's June 2026 fix for it.

## Workflows
- **`vulnerable-v6.yml`** — `pull_request_target` + `checkout@v6` fetching the fork HEAD → RCE with secrets.
- **`injection.yml`** — *always active* (separate from the rotation below). `run:`-block shell injection:
  the PR title is interpolated into a shell → RCE with secrets, **no checkout involved** (so `checkout@v7`
  doesn't help). See `attacker/injection-payload.md`.
- **`fixed-v7.yml`** — same logic, `checkout@v7`, refuses the untrusted checkout by default.
- **`bypass-v7.yml`** — `checkout@v7` but a manual `git fetch` of the PR ref → bug is back.
- **`defended-environment.yml`** — *disabled by default*. `environment: pr-checks` (required reviewers)
  pauses every PR run for manual approval, layered on `checkout@v7`. The belt-and-suspenders control.
  `bootstrap.sh` creates the `pr-checks` environment (with you as reviewer) automatically, so the gate
  works out of the box — just enable the workflow with `WORKFLOW=defended-environment`.

`bootstrap.sh` keeps exactly one active (renames the rest to `*.yml.disabled`). Select with
`WORKFLOW=<name>`; default is `vulnerable-v6`. See `attacker/README.md` for the walkthrough and the
talk's `FACILITATOR.md` for the stage script.

## Why it works
`pull_request_target` runs in the **base repository's** context: it gets the repo's secrets and a
write-scoped `GITHUB_TOKEN`, *before* any code review. Checking out and executing the PR author's
code in that context hands those secrets to an anonymous stranger.
