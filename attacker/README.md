# Attacker's-eye view — Demo 1

You play an anonymous external contributor. You never need write access to the target.

## Setup (once, before the talk)
1. Open https://webhook.site and copy your unique URL.
2. In `attacker/package.json`, replace `https://webhook.site/efcb90c8-308f-4500-bee5-7a3a44cd8719` with it.

## The attack (live)
1. **Fork** `vuln-pwn-request` from a *different* GitHub account (your "attacker" account).
2. In the fork, overwrite `package.json` with the malicious `attacker/package.json` — the **only** change is the `test` script, which reads `$DEPLOY_TOKEN` and beacons it to your webhook.
3. Open a pull request against the target's `main`.
4. `pull_request_target` fires in the **base** context → the vulnerable workflow checks out *your* fork HEAD and runs `npm test` → your script runs **with the base repo's `DEPLOY_TOKEN` in the environment**.
5. Watch the secret land in your webhook.site tab. You never touched the target's settings.

## The three acts of the demo
| Active workflow | Result |
|-----------------|--------|
| `vulnerable-v6.yml` | 🟥 Secret exfiltrated — the classic pwn request |
| `fixed-v7.yml`      | 🟩 Job **fails** — v7 refuses the untrusted checkout |
| `bypass-v7.yml`     | 🟥 Secret exfiltrated again — manual `git fetch` defeats v7 |

Toggle which file is active by renaming the other two to `*.yml.off` (or use the `WORKFLOW` arg in `bootstrap.sh`).

> The payload is a harmless GET to *your* webhook. Swap in nothing real.
