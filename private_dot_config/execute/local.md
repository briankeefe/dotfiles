# Local settings for the `execute` skill

## Models

- Planning consultation: Claude Sonnet 5.5 on Bedrock (T3: `omp` provider; vanilla Claude Code:
  `--model sonnet`, configured in `~/.claude/settings.json`, after `aws sso login --profile kubera`).
- Reviews, second opinions and delegated work use Sonnet. Use Opus only when Brian asks for it.
- Sanity check reviewer: Claude Sonnet 5.6 (`amazon-bedrock/us.anthropic.claude-sonnet-5-6`;
  T3 `delegate_task` `target.model`, or the omp `task` agent's configured model). Approved for this
  role only.
- Direct Anthropic and OpenAI accounts stay signed out.
- Native subagents aren't Foreman workers.

## Writing voice

- The `brian-voice` skill (`~/code/skills/skills/brian-voice/SKILL.md`) for PR bodies, review
  comments and anything sent as Brian.

## Paths

- Code root for `execute clean worktrees`: `/Users/brian/code`.

## Repository runbooks

- **Kubera app:** read `~/.omp/agent/kubera.md`. Its review gate is KoalaCode:
  `~/.omp/agent/kubera-review.md`, read before publication (Joey runs on open), `update-pr`,
  `shepherd-pr`, review and readiness. Cursor `/check` is not Kubera's gate.

## Feature demo video (only when requested)

Use the existing `playwright-demo-kit` checkout and its `README.md`. Confirm the frontend **and
backend** target are safe for demo actions; no hardcoded credentials or recorded secrets. From the
kit root set `PLAYWRIGHT_BASE_URL` and existing demo auth variables, then run the one feature spec
and render under **one** lock:

```bash
DEMO_SLUG=<ticket-or-work-slug> python3 scripts/with-recording-lock.py -- sh -c 'npx playwright test -c playwright.demo.config.ts tests/demo/<feature>.demo.spec.ts && npm run demo:render'
```

`DEMO_SLUG=<slug> npm run demo:flow` records **all** specs and renders the newest video; use it only
deliberately. Don't capture with bare `npx playwright test`, split test and render for a showcase,
delete the lock file or bypass a busy lock (the macOS lock spans the recorder; its JSON slug/time is
informational, not a stale timeout, and it protects this Mac only). Report the actual video path and
observed result.
