# AGENTS.md

Guidance for AI agents (and humans) working in this repo.

## What this project is

A library + CLI + Claude Agent Skill that renders a `Trip` (plain data) into a
single self-contained HTML itinerary, and that can autofill the trip's bookings
from Gmail/Calendar/`.ics`. Read `docs/PLAN.md` first.

## Ground rules

- **Core stays dependency-free.** No runtime `dependencies` in `package.json`.
  OAuth connectors, PDF export, etc. go in separate adapter packages.
- **Read-only on user accounts.** Never send, modify, or delete a user's email
  or calendar. Connectors only read.
- **No personal data in the repo.** The sample trip is fictional. Real trips are
  git-ignored (`*.local.json`, `/private/`). Do not commit confirmation codes,
  addresses, names, or emails.
- **Content vs. presentation.** Data shape lives in `src/types.ts`; appearance in
  `src/themes.ts` + `src/render.ts`. Keep them separate.

## Where things live

| Task | File |
|---|---|
| Change the data model | `src/types.ts` (+ `schema/trip.schema.json`) |
| Add/adjust a component | `src/render.ts` (`renderBlock`) |
| Add a theme | `src/themes.ts` |
| Add an email provider | `src/parsers.ts` (+ `skill/wayfare/references/booking-providers.md`) |
| Add a data source | `src/connectors.ts` |
| Change orchestration | `src/autofill.ts` |
| CLI commands | `src/cli.ts` |

## Before you finish

```bash
npm run typecheck && npm test && npm run example
```

All three must pass. Update this file and `docs/PLAN.md` when you change
architecture or add a subsystem, so the next agent can resume cleanly.

## Secrets

Never write a secret into any file: code, config, docs, notes, prompts, submission notes, logs or commit messages. That covers API keys (RevenueCat and Stripe `sk_` keys included), Supabase service role keys and JWT secrets, access tokens (Codemagic, Vercel, GitHub, Expo), deploy keys, and the contents of `.p8` or `.pem` files. Write where the secret lives instead, for example "RevenueCat dashboard > API keys" or "Supabase secrets", and read it from an environment variable. The secret-scan check (`.github/workflows/secret-scan.yml`, rules in `.gitleaks.toml`) fails any pull request that adds one. If a real secret was ever committed, removing it is not enough: say so, so the key gets rotated.

## Private details

This repo is public. Nothing private goes in it: no personal contact details, home folder or cloud drive paths, links to private docs, chats or agent sessions, account, organization or payment ids, notes about which account is used where, hosting or DNS account details, names of the owner's private repos, and no private working notes. Working notes means plans, backlogs, progress or status logs, handoffs, session logs, TODO and triage lists, and agent memory. Keep those in a private place and leave at most a one-line pointer here ("kept privately by the maintainer"). Examples come from invented or public sources, never from the owner's own setup retold in generic words. Use `example.com` addresses and `/Users/<you>/` style placeholders.

Turn on the pre-push hook once per clone with `git config core.hooksPath .githooks`; it runs `python3 scripts/check-private-info.py` on what you push and stops the push if anything matches. The `privacy-check` workflow runs the same check on every push and pull request and fails without showing what matched. A file that looks like a working note but is public on purpose (a template, a contributor guide) is listed in `.github/private-notes-allow.txt`. A branch is public as soon as it is pushed, so a fix after the fact still leaves the old commit readable until it is purged.
