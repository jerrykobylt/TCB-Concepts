# Claude instructions

## Money rules (Jerry, 2026-12-17)

For every Claude Code account and session, on Jerry's PC or in the cloud.

- **CI runs only on Jerry's PC:** `runs-on: [self-hosted]`. Never `ubuntu-latest`, `windows-*`, `macos-*` or a
  hosted fallback. Scheduled jobs that aren't CI may stay on GitHub.
- **Batch Vercel deploys:** each push to GitHub is a paid Vercel build. Commit locally as you go and push in batches,
  not after every small change.
