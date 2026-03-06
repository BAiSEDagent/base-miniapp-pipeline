# Base Mini App Engineering Playbook (v0)

Deterministic build path so shipping a mini app becomes repeatable.

## 0) Definition of Done
A mini app is **submit-ready** when all are true:
- `/.well-known/farcaster.json` is valid and live
- `accountAssociation` is valid (header/payload/signature non-empty)
- metadata fields complete (`primaryCategory`, `tags`, description, images, og fields, webhookUrl)
- `frame.subtitle` <= 30 chars
- app preview + launch works in Base/Farcaster tools
- webhook endpoint responds successfully

## 1) Build Order (never skip)
1. Scaffold app + manifest + webhook route
2. Implement app shell and core action
3. Wire wallet + paymaster + fallback
4. Add account association from Base Build
5. Run preflight + live verify + submit-ready checks
6. Manual production deploy and alias verification

## 2) Manifest Requirements
- Path: `public/.well-known/farcaster.json`
- Required root: `accountAssociation`, `frame`
- Required frame: `version`, `name`, `iconUrl`, `homeUrl`, `splashImageUrl`, `splashBackgroundColor`, `primaryCategory`, `tags`
- Critical optional for featuring: `description`, `screenshotUrls`, `heroImageUrl`, `tagline`, `ogTitle`, `ogDescription`, `ogImageUrl`, `webhookUrl`, `noindex`
- Hard limit: `subtitle` max 30 chars

## 3) Featured Guideline Mapping
- Product: clear onboarding, no dead ends, visible user identity
- Design: mobile-first, 44px touch targets, clear hierarchy/contrast
- Notification: title<=32, body<=128, same-domain target URLs
- Technical: client-agnostic copy/links, in-app auth, sponsored tx, batched tx where possible

## 4) Common Failure Modes
- Old deployment still live (auto-deploy not triggered)
- Correct local manifest, stale production manifest
- subtitle length invalid (>30)
- account association from wrong session copied
- missing webhookUrl causes metadata red

## 5) Fast Recovery Checklist
- `base-miniapp preflight`
- `base-miniapp verify --url <domain>`
- if stale production: `vercel --prod --yes`
- recheck `/.well-known/farcaster.json`
- run `base-miniapp submit-ready --url <domain>`

## 6) "Only UI/UX left" handoff format
When technical layer is complete, hand to UI/UX with only:
- information architecture
- visual direction
- microcopy
- motion tuning
- empty/error/loading states polish
