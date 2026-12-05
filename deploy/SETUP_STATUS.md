# Setup status — 18 October 2026

Production cutover is complete.

- Server: `bragi@192.168.1.241`, Debian 13, host `old-macbook-server`.
- Canonical code and deployment checkout: `/home/bragi/.openclaw/workspace/PremierLeagueFantasyBot`.
- Private strategy override and persistent runtime data remain under `/home/bragi/apps/fpl-bot`.
- Codex CLI 0.163.0 uses a direct ChatGPT device login completed by the user.
  No existing Codex login file was copied to the server. No OpenAI API key is used.
- The server holds only the Telegram credentials needed by Python; both `getMe`
  and `getChat` succeeded. Credential files have mode 600.
- All 82 tests passed on the Mac and server with the repository test configuration.
- A live-data reviewed preview completed successfully: source `deterministic+codex-web`,
  six research sources, with source URLs verified against real web-tool events.
  The review retained `hold` and `chip:none`; this was a setup preview, not a deadline decision.
- Both user systemd timers are active and enabled; `Linger=yes` persists after logout.
- Daily lightweight refresh: 06:00 UTC. No AI runs during deadline refresh.
- Next researched plan starts: GW8, 23 October 2026 at 15:30 UTC / 17:30 Amsterdam,
  two hours before the 17:30 UTC / 19:30 Amsterdam deadline. Delivery follows computation.
- Python validates reviewed choices and sends Telegram. Review failures retain the engine
  choices; delivery failures retry with normal deadline and duplicate guards.
- GitHub cron removed; manual dispatch retained. Verified no queued or running workflow
  at cutover. Commit: `be9347b810f95bef56edb27e14248c49647c0014`.
- No Telegram message was sent during setup.

Operations: see `deploy/README.md`. Keep the server squad file current after FPL moves.
The complete local source, squad updates, tests and saved reviews are published
on GitHub with the user's explicit approval for the public repository. The merge
preserves both GitHub delivery history and local reviews. The active deployment
is a Git checkout of the same revision; future updates use `git pull --ff-only`.
Credentials, server overrides and live runtime data were verified unchanged
while converting the deployment to Git. A pre-migration backup is saved under
`.server/backups/`.
Server overrides are ignored in `config/strategy.local.yaml`; live state, logs and
outputs are preserved in `.server/runtime/` outside tracked files. Update code
with `git pull --ff-only`. Server runtime data remains authoritative.

## Weekly audit migration

The Mac's authenticated squad sync and weekly audit automations are paused.
The server weekly audit is enabled for Tuesdays at 09:00 Europe/Amsterdam,
starting 20 October 2026. It explicitly uses `gpt-6.1-sol` with high reasoning
through the saved ChatGPT login. An initial audit completed successfully on
18 October at 10:30 UTC. Reports live in `.server/runtime/outputs/strategy_review.md`;
status lives in `.server/runtime/state/weekly_audit.json`. No Telegram message
was sent. Findings are proposals only; no strategy or squad changes are applied.
The audit packet includes sanitized effective schedule settings and status,
not credential files or the private configuration override. All 86 tests pass.

The deadline research review is also explicitly pinned to GPT-6.1 Sol with high
reasoning. Its review timeout is 20 minutes, inside the 45-minute service budget.
Python retains the engine plan if research fails or times out.

Weekly audit reports are now automatically committed and pushed to GitHub main
at `outputs/strategy_review.md`, using a repository-only server deploy key.
Only the report is published; strategy/code findings remain proposals. The job
uses a disposable clone and non-forced push, leaving production state untouched.
