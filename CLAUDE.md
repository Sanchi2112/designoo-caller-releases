## Secrets — hard rules (never break)
1. Never print, echo, log or paste a secret value in terminal output, reports, commits, PRs or docs. Refer to secrets by NAME + location + first 4 chars + length only.
2. Never commit secrets: no .env*, *.pem, *.key, service-account JSON, creds.json, auth_info/, tokens. If one is found tracked, STOP and report — do not "fix" by rewriting history without approval.
3. Client apps (Electron, Expo/mobile, Android, browser bundles) are PUBLIC. They may only ship: Supabase URL, anon/publishable key, public API base URLs, Firebase client config. Never S3/R2 keys, service_role, sb_secret_, GitHub PATs, CRON_SECRET, Bitrix webhooks, Google client secrets, pdf-server/WA secrets, Telegram tokens, MCP URLs.
4. Packaged client env files are GENERATED from an allowlist script — never copy the developer's .env into a build (no `extraResources: .env`).
5. Every client build runs a guard that fails if the packaged env/bundle contains a non-allowlisted name or a secret pattern (AKIA, github_pat_, ghp_, sb_secret_, service_role JWT, GOCSPX, PRIVATE KEY, Bitrix /rest/<id>/<token>/).
6. Server-only values live in Coolify env (or the box's root-only .env files, mode 600) — never in a client, never in git.
7. Uploads/downloads from clients use server-signed URLs or authenticated server routes — clients never hold storage credentials.
8. Secrets never go in URLs/query strings (they end up in access logs) — use headers.
9. If a secret is exposed anywhere (repo, installer, log, chat, transcript): report immediately with rotation order; rotation beats cleanup.
10. When a user pastes a secret into this session: use it only to set it where asked, via env/stdin, then tell the user which transcript file holds it.

### Secret scan hook (gitleaks)
- `.githooks/pre-commit` scans staged changes with gitleaks using `.gitleaks.toml` (gitleaks defaults + the rule 5 patterns).
- Enable once per clone: `git config core.hooksPath .githooks`. If the clone already has local hooks in `.git/hooks` (e.g. graphify's), leave `core.hooksPath` unset and add `.git/hooks/pre-commit` containing `exec sh "$(git rev-parse --show-toplevel)/.githooks/pre-commit"` instead.
- Install gitleaks: Windows `winget install --id Gitleaks.Gitleaks` or `scoop install gitleaks`; macOS `brew install gitleaks`; Linux: binary from https://github.com/gitleaks/gitleaks/releases. Until it is installed the hook prints a loud warning and lets the commit through.
- Full-tree scan: `gitleaks dir . --config .gitleaks.toml --redact` (gitleaks < 8.19: `gitleaks detect --no-git --source . --config .gitleaks.toml --redact`).

## Commit and push by Claude Code
- After a task, run the build ONCE. Only if build and tests pass: commit and push yourself to the branch this repo deploys from.
- Stage explicit file paths only. Never git add -A or "git add .". Use git --literal-pathspecs for paths with [id] or (app).
- Run git status before commit and list the staged files in the report.
- Never stage .env* files, or any file you did not change for this task.
- Never force push, never rewrite history, never skip hooks. If push is rejected, stop and report.
- One commit per task, clear message. Do not push several times in a row: every push redeploys the live app.
- STOP and do not push (report and wait) when: the build or a test fails, a DB migration or schema change is involved, unexpected files are changed, or the task touches secrets, auth or permissions.
- After push, wait for the deploy and check the live health URL if the app has one; say pass or fail. If it fails, say so at the top of the report.
- End every task with one report, simple language first: what changed, files, build result, commit sha, deploy + health result, anything Yashika must do by hand.

### Never stage in this repo
- *.apk, *.aab, build output and any .env* file

## Coolify access
- The Coolify API is only on the server, at http://127.0.0.1:8800. Call it over SSH, with the token read ON the server from /root/.coolify-token inside the same command. The token is never printed, never copied to this PC, never put in a file here, never used with curl -v.
- Print only the HTTP status and the JSON fields you need. Never print env values (list env NAMES only).
- Example shape: ssh -i ~/.ssh/hetzner_designoo root@187.127.178.173 'T=$(cat /root/.coolify-token); curl -s -w "%{http_code}" -H "Authorization: Bearer $T" http://127.0.0.1:8800/api/v1/applications'
- Touch only the app the task names. If Coolify refuses a change, stop and report. See docs/INFRA.md "Coolify access from this PC" (utility repo).

## Basic functions on everything new (standing rule)

Whenever a build adds a new kind of record, list, master, section or page where
people create things, it must ship with ALL of these in the same build, without
being asked:

1. Add — create new.
2. Edit — change it after creating (follow the existing reverse + corrected
   copy pattern where the record is posted / final).
3. Delete — with a confirm box; soft delete / archive with Restore where the
   record is referred to elsewhere; reason asked where others depend on it.
4. Remove a row — any line inside the record can be removed and added back.
5. Select multiple — tick boxes on the list with a bulk bar ("N selected"):
   bulk delete at minimum, plus the bulk actions that make sense for it.
6. Merge — wherever two entries can be duplicates of the same thing (items,
   vendors, customers, makes, packing lists and similar): select two or more →
   Merge, with a preview of what moves where.
7. Search — a search box on the list, and in-page search on long pages.
8. Filters and sort on the list where it has a status, date, person or type.
9. "Leave this page?" box (Stay here / Save as draft / Discard) on every create
   and edit screen — use the repo's shared component (build one the first time
   it is needed).
10. This repo holds APK release files only; the screens are built in
    designoo-caller, where this rule applies in full (same on phone and web,
    permission by department + position on the server, every write recorded
    with the actor and an audit row).

Add these on top of the existing page — never remove or change the existing
search, filters, table or layout.

If one of these truly does not apply, say why. Every build report must end with
this table, one row per function: Built / Not needed (reason). A report without
the table is not complete.

## Wait-for-deploy loops: maximum number of tries (rule, 2026-12-09)
Every loop that waits for a deploy, a health check, a container or a job must have a
**maximum number of tries**, and must report a failure when it reaches it. Never write
`while true` or `until <check>; do sleep 15; done` with no limit. Shape:
`ok=; for i in $(seq 1 40); do <check> && { ok=1; break; }; sleep 15; done; [ -n "$ok" ] || echo "FAILED: gave up after 40 tries"`
