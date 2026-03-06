# Base Miniapp Pipeline (MVP)

CLI to answer: **Can we submit right now?**

## Commands

```bash
base-miniapp create-base-miniapp <name>
base-miniapp preflight [--manifest public/.well-known/farcaster.json]
base-miniapp verify --url https://your-app.vercel.app
base-miniapp submit-ready --url https://your-app.vercel.app
base-miniapp can-submit --url https://your-app.vercel.app
base-miniapp ship-report --url https://your-app.vercel.app
base-miniapp shipbook-plan <name>
```

## What it checks
- Manifest schema sanity
- `accountAssociation` completeness
- URL format (`https://`)
- subtitle length (`<= 30`)
- local asset presence (for known frame image urls)
- live manifest fetch + JSON parse
- webhook health check
- submit blocker report with buckets:
  - SUBMIT BLOCKER
  - FEATURE RISK
  - GROWTH GAP

## Playbook
- `docs/BASE_MINIAPP_ENGINEERING_PLAYBOOK.md`

## Taxonomy (Phase 1)
- `base-contracts`
- `base-miniapps`
- `base-cdp`
- `base-paymaster`
- `base-farcaster`
- `base-growth`

## Quality gates
- tests pass
- build/lint pass
- secrets scan
- dependency audit
- docs complete

## Packaging path
OpenClaw skill -> ClawHub package -> GitHub Release

## 30-day roadmap
See `ROADMAP.md`.
