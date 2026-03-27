# Claude + GitHub Actions

CI/CD workflows that use Claude for automated code review, PR summaries, release notes, and documentation updates.

## Workflows

| Workflow | Trigger | What It Does |
|----------|---------|-------------|
| [PR Review](.github/workflows/pr-review.yml) | Pull request opened | Claude reviews the diff, comments on PR |
| [PR Summary](.github/workflows/pr-summary.yml) | Pull request opened | Claude writes a human-readable PR summary |
| [Release Notes](.github/workflows/release-notes.yml) | Tag push | Claude generates release notes from commits |
| [Doc Update](.github/workflows/doc-update.yml) | Push to main | Claude updates README if code changed significantly |

## Setup

1. Add `ANTHROPIC_API_KEY` to your repo's GitHub Secrets
2. Copy desired workflow files to `.github/workflows/`
3. Push and watch Claude review your PRs

## Topics

`github-actions` `claude` `code-review` `ci-cd` `automation` `developer-tools`

## License

MIT
