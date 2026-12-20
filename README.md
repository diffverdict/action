<p align="center">
  <img src="https://raw.githubusercontent.com/diffverdict/diffverdict/main/assets/banner.svg" alt="DiffVerdict" width="100%">
</p>

# DiffVerdict PR gate (GitHub Action)

Gate every pull request with [DiffVerdict](https://github.com/diffverdict/diffverdict): it scores the
diff, title and description on security, risk, code quality, testing, documentation and AI hygiene, then
decides **PASS**, **REVIEW** (a human must sign off) or **FAIL**, with every finding explained and a
concrete fix.

* One PR comment, updated in place on every push
* Inline annotations on the changed lines, and a job summary
* Optional SARIF upload to GitHub code scanning, labels, CODEOWNERS routing on REVIEW, auto-approval of
  low-risk PASS changes, agent evals and an LLM review pillar
* No dependencies: the engine is pure Python standard library, so the action needs nothing but the
  runner's `python3` and `git`

## Usage

```yaml
# .github/workflows/diffverdict.yml
name: diffverdict
on: pull_request          # not pull_request_target: that runs fork code with a write token

permissions:
  contents: read
  pull-requests: write    # the PR comment

jobs:
  diffverdict:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0    # DiffVerdict diffs base...head, so it needs the history
      - uses: diffverdict/action@v7
```

Then make the `diffverdict` check required (**Settings → Rules**) so a FAIL blocks the merge.

`@v7` follows the latest 7.x release. Pin `@v7.3.0` or a commit SHA to freeze it.

### Result

| Decision | Check | Meaning |
|---|---|---|
| PASS | ✅ green | Safe to merge on the gate's evidence |
| REVIEW | ✅ green with a warning (or ❌ with `fail-on: review`) | A human should look; the comment says why |
| FAIL | ❌ red | Blocking finding, critical issue or very low score |

## Inputs

| Input | Default | What it does |
|---|---|---|
| `fail-on` | `fail` | `fail`: fail the check only on FAIL. `review`: fail on REVIEW too. `never`: report only |
| `comment` | `true` | Post (and keep updating) one PR comment |
| `annotations` | `true` | Inline annotations on changed lines |
| `config` | | Path to `diffverdict.toml` (default: repository root, read from the **base** branch) |
| `sarif` | `false` | Upload SARIF to code scanning (needs `security-events: write`) |
| `import-sarif` | | SARIF files from other scanners (Semgrep, CodeQL…) to merge, one per line |
| `labels` | `false` | Label the PR with decision, risk and size |
| `request-reviewers` | `false` | On REVIEW, request the CODEOWNERS of the changed files |
| `approve` | `false` | Approve low-risk PASS PRs from members (needs the repo setting that lets Actions approve PRs) |
| `llm` | `false` | Add the LLM Review pillar (needs `ANTHROPIC_API_KEY` in the job env; never fails a PR alone) |
| `agent-eval-suite`, `agent-eval-agent`, `agent-eval-trials`, `agent-eval-args`, `agent-eval-results`, `agent-eval-baseline` | | Gate changes to an AI agent on its eval suite ([agent-eval-kit](https://github.com/diffverdict/diffverdict/blob/main/docs/agent-eval.md)) |
| `github-token` | `github.token` | Token for the comment, labels and reviews |
| `engine-ref` | `v7.3.0` | Engine release to run (a tag of `diffverdict/diffverdict`) |

**Outputs:** `decision` (`pass` / `review` / `fail`) and `score` (0-100).

## DiffVerdict Cloud

Add `DIFFVERDICT_SERVER` and `DIFFVERDICT_API_KEY` to the job's `env` (from secrets) and the review runs
on [DiffVerdict Cloud](https://diffverdict.com) with your organization's central policy, history and
dashboards. Nothing else changes.

## More

* Configuration reference: [diffverdict.toml](https://github.com/diffverdict/diffverdict/blob/main/diffverdict.toml)
* Every option of every integration: [docs/integrations.md](https://github.com/diffverdict/diffverdict/blob/main/docs/integrations.md)
* GitLab, Bitbucket, Azure Pipelines, Jenkins, CircleCI, Gitea, pre-commit, Claude Code:
  [the main repository](https://github.com/diffverdict/diffverdict#integrations)
* Issues and source: [diffverdict/diffverdict](https://github.com/diffverdict/diffverdict)

This repository only holds the action; it fetches the pinned engine release at run time.
Licensed under [Apache-2.0](LICENSE).
