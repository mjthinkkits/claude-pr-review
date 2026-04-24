# Changelog

All notable changes to this project will be documented in this file.

## [1.0.0] - 2026-04-24

### Added
- Initial public release as GitHub Action on the Marketplace
- `claude_pr_review.py` CLI tool (591 lines, zero external dependencies — pure stdlib)
- GitHub Action wrapper (`action.yml`) with composite steps
- Smart confidence scoring (HIGH/MEDIUM/LOW) based on diff size and complexity
- Cost tracking per run (input/output tokens + USD estimate)
- Verdict system (APPROVE / COMMENT / REQUEST_CHANGES)
- Structured review sections: Summary, Security, Quality, Suggestions
- Line-specific feedback inline in the PR comment
- Test suite (346 lines, covers confidence scoring, GitHub API, review logic)
- Three real-world sample outputs in `samples/`

### Pricing
- Free tier (BYOK): bring your own Anthropic API key, unlimited usage
- Pro tier: hosted proxy + usage dashboard, coming soon — join the waitlist
