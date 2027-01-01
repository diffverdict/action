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
* Optional: SARIF for code scanning, labels, CODEOWNERS routing on REVIEW, auto-approval of low-risk PASS
  changes, merged results from other scanners, agent evals and a Claude review pillar
* No dependencies and no account: the engine is pure Python standard library, so the action needs nothing
  but the runner's `python3` and `git`, and nothing leaves your runner unless you turn on `llm`

<p align="center">
  <img src="https://raw.githubusercontent.com/diffverdict/diffverdict/main/docs/images/flow-github.svg" alt="Open a PR, the action runs, DiffVerdict reviews, results on the PR" width="100%">
</p>

## Set it up in 3 steps

**1. Add the workflow** as `.github/workflows/diffverdict.yml` in the repository you want to gate:

```yaml
name: diffverdict
on:
  pull_request:   # not pull_request_target: that runs fork code with a write token
    types: [opened, synchronize, reopened, edited]   # edited: a new title or description is reviewed too
  merge_group:    # only if you use a merge queue: lets this check report there

permissions:
  contents: read
  pull-requests: write    # the PR comment

jobs:
  diffverdict:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v5
        with:
          fetch-depth: 0    # DiffVerdict diffs base...head, so it needs the history
      - uses: diffverdict/action@v7
```

**2. Open a pull request** with that file. DiffVerdict reviews this PR first: you'll see a
**diffverdict** check and one comment.

**3. Make the check required**, so a FAIL blocks the merge: **Settings → Rules → Rulesets → New branch
ruleset →** target your default branch **→ Require status checks to pass →** add **diffverdict** → save.

`@v7` follows the latest 7.x release. Pin `@v7.11.0` or a commit SHA to freeze it.

### What you'll see

| Decision | Check | Meaning |
|---|---|---|
| PASS | ✅ green | Safe to merge on the gate's evidence |
| REVIEW | ✅ green with a warning (❌ with `fail-on: review`) | A human should look; the comment says why |
| FAIL | ❌ red | Blocking finding, critical issue or very low score |

<p align="center">
  <img src="https://raw.githubusercontent.com/diffverdict/diffverdict/main/docs/images/example-report.png" alt="Example DiffVerdict PR comment: FAIL with two blocking findings" width="85%">
</p>

## Inputs

| Input | Default | What it does |
|---|---|---|
| `fail-on` | `fail` | `fail`: fail the check only on FAIL. `review`: fail on REVIEW too. `never`: report only |
| `comment` | `true` | Post (and keep updating) one PR comment |
| `annotations` | `true` | Inline annotations on changed lines |
| `config` | | Path to `diffverdict.toml` (default: repository root, read from the **base** branch) |
| `sarif` | `false` | Upload SARIF to code scanning (needs `security-events: write`) |
| `import-sarif` | | SARIF files from other scanners (Semgrep, CodeQL…) to merge, one per line; only results on added lines count |
| `labels` | `false` | Label the PR with decision, risk and size (`diffverdict/pass`, `diffverdict/risk-low`, `diffverdict/size-m`) |
| `request-reviewers` | `false` | On REVIEW, request the CODEOWNERS of the changed files |
| `approve` | `false` | Approve low-risk PASS PRs from members (needs the repo setting that lets Actions approve PRs) |
| `llm` | `false` | Add the LLM Review pillar (needs `ANTHROPIC_API_KEY` in the job env; never fails a PR alone) |
| `agent-eval-suite`, `agent-eval-agent`, `agent-eval-trials`, `agent-eval-args`, `agent-eval-results`, `agent-eval-baseline` | | Gate changes to an AI agent on its eval suite ([agent-eval-kit](https://github.com/diffverdict/diffverdict/blob/main/docs/agent-eval.md)) |
| `github-token` | `github.token` | Token for the comment, labels and reviews |
| `engine-ref` | `v7.11.0` | Engine release to run (a tag of `diffverdict/diffverdict`) |

**Outputs:** `decision` (`pass` / `review` / `fail`) and `score` (0-100).

## Recipes

**Roll out without blocking anyone** for the first weeks, then switch to `fail`:

```yaml
      - uses: diffverdict/action@v7
        with:
          fail-on: never
```

**Strict: a human must approve every REVIEW**, and route it to the right owners:

```yaml
      - uses: diffverdict/action@v7
        with:
          fail-on: review
          request-reviewers: true
          labels: true
```

**Code scanning** (findings in the Security tab; needs code scanning on the repository):

```yaml
permissions:
  contents: read
  pull-requests: write
  security-events: write
# ...
      - uses: diffverdict/action@v7
        with:
          sarif: true
```

**Merge another scanner's results** into the same verdict:

```yaml
      - run: pipx run semgrep scan --config auto --sarif --output semgrep.sarif || true
      - uses: diffverdict/action@v7
        with:
          import-sarif: semgrep.sarif
```

**Add Claude as a reviewer** (semantic issues rules can't see; it can ask for a human but never fails a
PR on its own):

```yaml
      - uses: diffverdict/action@v7
        with:
          llm: true
        env:
          ANTHROPIC_API_KEY: ${{ secrets.ANTHROPIC_API_KEY }}
```

**Use the verdict in later steps:**

```yaml
      - uses: diffverdict/action@v7
        id: gate
      - if: steps.gate.outputs.decision == 'review'
        run: echo "DiffVerdict asks for a human review (score ${{ steps.gate.outputs.score }})"
```

**Tune the rules** with a `diffverdict.toml` at the repository root
([every key, with defaults](https://github.com/diffverdict/diffverdict/blob/main/diffverdict.toml)). It is
read from the base branch, so a pull request can't loosen the rules that judge it.

## Troubleshooting

| Symptom | Fix |
|---|---|
| No comment on PRs from forks | Expected: GitHub gives forks a read-only token. The check and annotations still work. Don't switch to `pull_request_target`. |
| "base not found" / `bad revision` | Add `fetch-depth: 0` to the checkout step. |
| A red check doesn't block merging | Make **diffverdict** a required status check (step 3). |
| Comment fails with 403 | Add `pull-requests: write` to `permissions`; check **Settings → Actions → General → Workflow permissions**. |
| `approve` does nothing | Turn on **Settings → Actions → General → Allow GitHub Actions to create and approve pull requests**. |
| A rule fires on code that's fine | Override it in `diffverdict.toml` and [tell us](https://github.com/diffverdict/diffverdict/issues/new/choose). |

## Gitea and Forgejo

The action runs on Gitea and Forgejo Actions too. Reference it by full URL,
`uses: https://github.com/diffverdict/action@v7`, and leave `sarif` off. Step by step:
[Gitea / Forgejo guide](https://github.com/diffverdict/diffverdict/blob/main/integrations/gitea/README.md).

## DiffVerdict Cloud

Add `DIFFVERDICT_SERVER` and `DIFFVERDICT_API_KEY` to the step's `env` (from variables and secrets) and the
review runs on [DiffVerdict Cloud](https://diffverdict.com), the hosted service, with your
organization's central policy, history and dashboards. Nothing else changes. [Create a free account](https://diffverdict.com/app#/signup)
to get an API key.

## More

* How a verdict is reached: [docs/how-it-works.md](https://github.com/diffverdict/diffverdict/blob/main/docs/how-it-works.md)
* Every option of every integration: [docs/integrations.md](https://github.com/diffverdict/diffverdict/blob/main/docs/integrations.md)
* GitLab, Bitbucket, Azure Pipelines, Jenkins, CircleCI, git hooks, Claude Code, MCP, claude.ai:
  [all integration guides](https://github.com/diffverdict/diffverdict/tree/main/integrations#integrations)
* Issues, discussions and source: [diffverdict/diffverdict](https://github.com/diffverdict/diffverdict)

This repository only holds the action; it fetches the pinned engine release at run time.
Licensed under [Apache-2.0](LICENSE).
