# workflows

Shared public GitHub Actions reusable workflow for Claude Code routines running
across Toni Aquino's Team Vault / squad-kb repos (`toniaquino/*`). Generic CI
orchestration only — no proprietary content, no company data.

## Why this repo is public

GitHub does not support cross-repo `workflow_call` access to a *private* repo
under a personal (non-org) GitHub account. This was confirmed empirically
(2026-08-09): hosting the runner in a private repo and calling it cross-repo
from another private repo failed with `422 workflow was not found`. Public
repos have no such restriction — that's the only reason this exists here
instead of alongside the actual KB content.

## What's in here

- `.github/workflows/reusable-routine-runner.yml` — the shared
  cache/install/clone/run logic every routine workflow calls via
  `workflow_call`, instead of duplicating ~40 lines of boilerplate per squad.

## Usage

From a calling repo's workflow file:

```yaml
jobs:
  my-job:
    uses: toni-aq/workflows/.github/workflows/reusable-routine-runner.yml@main
    with:
      repo_name: some-squad-kb
      prompt_path: .github/prompts/routine-a.md
      model: claude-sonnet-5
      job_display_name: "weekly synthesis"
    secrets:
      ANTHROPIC_API_KEY: ${{ secrets.ANTHROPIC_API_KEY }}
      CLAUDE_CODE_OAUTH_TOKEN: ${{ secrets.CLAUDE_CODE_OAUTH_TOKEN }}
      GH_PAT: ${{ secrets.GH_PAT }}
      ATLASSIAN_API_TOKEN: ${{ secrets.ATLASSIAN_API_TOKEN }}
      ATLASSIAN_EMAIL: ${{ secrets.ATLASSIAN_EMAIL }}
      SLACK_BOT_TOKEN: ${{ secrets.SLACK_BOT_TOKEN }}
      DRY_RUN: ${{ secrets.DRY_RUN }}
```

**Claude login.** Pass either secret, or both. When `CLAUDE_CODE_OAUTH_TOKEN` (made with `claude setup-token`) is
set, runs use that Claude plan and the API key is removed from the environment. When it is empty or missing, runs use
`ANTHROPIC_API_KEY` as before. To switch back to API billing, delete the `CLAUDE_CODE_OAUTH_TOKEN` secret in the calling
repo; no workflow change is needed. The job log says which login a run used. On the plan login, `total_cost_usd` in the
cost ledger is Claude Code's estimate of what the run would have cost on the API, not a charge.

**Use explicit per-secret passthrough, not `secrets: inherit`.** Confirmed
empirically (2026-08-09, `organize-squad-kb` pilot): `secrets: inherit` from
a caller in one GitHub account (`toniaquino`) to this repo's workflow in a
different account (`toni-aq`) resulted in the called job failing before a
runner was even allocated (no logs, ~3-6s failure) -- almost certainly a
required-secrets validation failure, i.e. `inherit` did not reliably carry
the secrets across the account boundary. Switching to explicit per-secret
assignment (as above) fixed it on the first try. `secrets: inherit` may
well work fine for same-owner cross-repo calls; it just isn't proven here
and isn't worth re-testing when the explicit form is equally short and
known-good.

See the workflow file's own header comments for the full input/secret list
and for what it deliberately does NOT support (routine-specific one-off
secrets — see the Routine 8 note).

## Isolated mode (`isolate: true`)

The single-job path runs the model with a shell and every secret in its environment, over text anyone at the company
can post in Slack or Jira. Isolated mode removes that exposure for routines that can work as "edit files, then a script
does the rest":

1. **`model` job.** Clones the target repo, runs the duplicate-run guard and the pre-fetch script (the only step with
   secrets), then removes the git credential from the clone. The model runs in a separate step with only
   the Claude login and only the tools in `tools` (default `Read,Edit,Write,Glob,Grep`: no shell, no web). Its
   changed files and `results.json` are packed into one tar and uploaded.
2. **`finish` job**, on a fresh runner. Treats the tar as untrusted data: regular files only, nothing outside
   `apply_allow`, no `.git`, no links, size and count limits, and any violation stops everything. It writes the files into
   a clean clone at the commit the model started from, then runs `post_script` from that clean clone (git, PR, Slack,
   digest) and records the cost.

Scripts are in `scripts/` and are checked out at `runner_ref`. Set `runner_ref` to the same commit SHA as the `uses:` line
(GitHub does not expose the called workflow's SHA to expressions), and pin callers to a commit SHA, not `@main`. Callers that do not set `isolate` run exactly as before. Residual risk: the model can still write any file it is
allowed to, so everything in the allowed paths is reviewed as a draft PR before it reaches `main`; and the Claude login
is in the model step, with no tool that can send it anywhere.

