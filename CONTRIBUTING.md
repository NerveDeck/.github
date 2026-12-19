# Contributing to NerveDeck

PRs are welcome but may take a while to review, and some will be declined to keep the scope small. Open an
issue before starting anything bigger than a bug fix. Repositories can have their own `CONTRIBUTING.md` with
build steps; this file covers what applies to all of them.

## Before you open a pull request

1. Read the repository's `LICENSE` and `NOTICE.md`. NerveDeck's code is licensed under the GNU AGPL 3.0 or
   later, and your contribution will be too. Themes are CC0.
2. Sign the [CLA](CLA.md). A bot asks you on your first PR.
3. Keep the change focused: one logical change per PR, explain the user impact, no unrelated cleanup.
4. Add no telemetry, and no new network calls, without discussing it in an issue first.
5. **No built-in credentials.** NerveDeck ships no API keys, OAuth client IDs or secrets, token proxies or
   accounts of its own. A plugin or feature that talks to an account-based service asks the user for their own
   credential and keeps it in the OS credential store. Nothing is baked in at build time.

## Commits and PRs

Write a short, plain subject line that says what changed. Fork the repo, branch from the default branch, and
open the PR against it. CI must pass.

## Need help?

See [SUPPORT.md](SUPPORT.md).
