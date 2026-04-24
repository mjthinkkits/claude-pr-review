# Claude PR Review

[![CI](https://github.com/mjthinkkits/claude-pr-review/actions/workflows/ci.yml/badge.svg)](https://github.com/mjthinkkits/claude-pr-review/actions/workflows/ci.yml)
[![GitHub Marketplace](https://img.shields.io/badge/marketplace-claude--pr--review-purple?logo=github)](https://github.com/marketplace/actions/claude-pr-review)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

AI-powered pull request reviews using Claude Sonnet. Drops into any repo as a GitHub Action, posts a structured review comment on every PR, and tells you how much each review cost.

> **Free forever with your own Anthropic API key (BYOK).** A hosted Pro tier with usage dashboards is in the works — [join the waitlist](mailto:pr-review@thinkkits.com?subject=Pro%20waitlist).

---

## Why this vs. the other PR review actions?

| Feature | This | Typical competing action |
|---|---|---|
| GitHub Action wrapper | ✅ | Usually CLI only |
| Zero Python dependencies (pure stdlib) | ✅ | pip install required |
| Confidence score per review | ✅ (HIGH/MEDIUM/LOW) | ❌ |
| Cost tracking (tokens + USD) | ✅ | ❌ |
| Structured verdict (APPROVE/COMMENT/REQUEST_CHANGES) | ✅ | Free-form only |
| Line-level feedback | ✅ | Sometimes |
| Test suite | ✅ (346 lines) | Often none |
| Real sample outputs published | ✅ | No |

## Quick start

Add `.github/workflows/pr-review.yml` to your repo:

```yaml
name: Claude PR Review

on:
  pull_request:
    types: [opened, synchronize, reopened]

jobs:
  review:
    runs-on: ubuntu-latest
    permissions:
      pull-requests: write
      contents: read
    steps:
      - uses: mjthinkkits/claude-pr-review@v1
        with:
          anthropic-api-key: ${{ secrets.ANTHROPIC_API_KEY }}
```

That's it. Every PR will get a Claude-written review comment. Cost per review typically runs $0.03–$0.08.

## Inputs

| Input | Required | Default | Description |
|---|---|---|---|
| `anthropic-api-key` | ✅ | — | Your Anthropic API key. Store as a GitHub secret. |
| `github-token` | ❌ | `${{ github.token }}` | Token with `pull-requests: write` permission. |
| `pr-url` | ❌ | auto | Only needed when running outside a `pull_request` event. |
| `post-comment` | ❌ | `true` | Whether to post the review as a PR comment. |
| `output-file` | ❌ | — | Optional path to save the review as markdown. |
| `model` | ❌ | `claude-sonnet-4-20250514` | Claude model id. |

## Outputs

| Output | Example |
|---|---|
| `review` | Full markdown review text |
| `confidence` | `HIGH` / `MEDIUM` / `LOW` |
| `verdict` | `APPROVE` / `COMMENT` / `REQUEST_CHANGES` |
| `cost-usd` | `0.042` |

Use them downstream, e.g. to block merges on `REQUEST_CHANGES` or to budget-cap Claude spend.

## CLI usage (no GitHub Action)

The same tool works as a standalone CLI:

```bash
export GITHUB_TOKEN=ghp_...
export ANTHROPIC_API_KEY=sk-ant-...
python3 claude_pr_review.py --pr https://github.com/owner/repo/pull/123 --post --show-cost
```

## Sample output

See [`samples/`](samples/) for three real reviews generated against live PRs:

- [`review_pr_642.md`](samples/review_pr_642.md) — security hook ($100 bounty)
- [`review_pr_643.md`](samples/review_pr_643.md) — Next.js template ($75 bounty)
- [`review_pr_644.md`](samples/review_pr_644.md) — changelog generator ($50 bounty)

## Pricing

See [PRICING.md](PRICING.md). TL;DR:

- **Free (BYOK):** unlimited, you pay Anthropic directly (~$0.05/PR).
- **Pro (waitlist):** $9/mo, 100 PRs included, we handle the Anthropic side.
- **Enterprise:** custom — `enterprise@thinkkits.com`.

## Contributing / issues

Open a GitHub issue on this repo. PRs welcome.

## License

MIT — see [LICENSE](LICENSE).
