# Repository Maintenance Progress

Last updated: 2027-01-02

This checklist tracks the multi-repository maintenance plan. All code changes must stay on feature/maintenance branches and be proposed through pull requests. Never push directly to `main`, force-push, rewrite history, delete repositories/branches, or change visibility. No secrets belong in commits.

## Main projects

### Code-Quest
- [x] Audit app structure and document current limitations.
- [x] Harden request and backup validation; improve error handling and API behavior.
- [x] Add API integration tests and update CI/dependency checks.
- [x] Replace write-enabled ZIP recovery workflow with read-only archive validation.
- [x] Verify GitHub Actions: 20 tests passed, TypeScript check passed, Vite build passed, 0 npm audit vulnerabilities on the validated run.
- [x] Verify Vercel preview root, `/api/health` and `/api/leaderboard` return HTTP 200.
- [ ] Review and merge PR #4.
- [ ] Manually inspect desktop/mobile layout at 1440×900 and 390×844.
- PR: https://github.com/parakandlabharath/Code-Quest/pull/4
- Preview: https://code-quest-kp6vo6lz9-parakandla-bharath.vercel.app

### Online-price-tracking (PricePulse India)
- [x] Audit React/TypeScript frontend, Express API, validation, tests, CI and deployment config.
- [x] Tighten product/notification/AI validation and optional retailer links.
- [x] Add per-instance AI rate limit and Express integration tests.
- [x] Fix chart date filtering, target-price validation, export/import error handling and local production start.
- [x] Replace dangerous archive extraction/push workflow with read-only validation.
- [x] Switch CI and Dependabot to the committed Bun lockfile.
- [x] Verify GitHub Actions: 17 tests passed, TypeScript check passed, Vite build passed.
- [ ] Vercel preview for latest commit is blocked by free daily deployment quota (HTTP 402; retry after 24 hours). Re-deploy and verify API routes when quota resets.
- [ ] Review and merge PR #5 only after the new preview API routes are verified.
- [ ] Manually inspect desktop/mobile layout at 1440×900, 390×844 and 360×800.
- PR: https://github.com/parakandlabharath/Online-price-tracking/pull/5
- Existing production: https://pricepulse-india-cxbn6qdac-parakandla-bharath.vercel.app
- Important: current production API paths still return the SPA shell until the routing fix is deployed. Live retailer refresh remains intentionally HTTP 501 until a verified provider is selected.

### Task-Collaboration
- [ ] Re-audit current main source and prior findings.
- [ ] Fix validation, identity/authorization, persistence and WebSocket issues where possible.
- [ ] Add tests, CI, Dependabot and interview-focused README.
- [ ] Verify Vercel preview and API behavior.
- [ ] Create reviewable PR; do not merge.
- Existing tracking issue: https://github.com/parakandlabharath/Task-Collaboration/issues/1

### Mana-Suraksha
- [ ] Re-audit current main source and prior findings.
- [ ] Review SMS/link/phone analysis, REST validation, persistence and tests.
- [ ] Connect SQL only if an existing supported persistence design can be verified; do not invent a database service or credentials.
- [ ] Add CI, Dependabot, documentation and Vercel deployment if compatible with the current project.
- [ ] Create reviewable PR; do not merge.
- Existing tracking issue: https://github.com/parakandlabharath/Mana-Suraksha/issues/2

## Portfolio and learning repositories

### Portfolio website
- [ ] Review existing portfolio PR and reconcile the actual current main branch before further edits.
- [ ] Verify GitHub Pages remains working and Vercel preview/live deployment.
- [ ] Update project links only after their PRs are merged and live URLs are verified.
- Existing PR: https://github.com/parakandlabharath/ParakandlaBharath-Portflio/pull/1

### Java-Basics-Practice
- [ ] Audit source, compile/tests, remove only obvious generated junk, improve README and CI.

### Java-Interface-Addition
- [ ] Audit examples, add tests/build workflow and explain interface-based addition clearly.

### DSA-Practice
- [ ] Audit existing exercises, add tests and improve explanations without inventing coverage.

### System-Design-Learning
- [ ] Audit notes, organize concepts and add interview-ready examples.

### Git-Learning
- [ ] Audit notes and examples, organize Git workflows and add interview questions.

### Profile README
- [ ] Update project highlights and live links only after project PRs are merged and URLs are verified.
- [ ] Keep the profile concise and factual; no contribution snake.
- PR for progress/profile update: pending.

## User-owned actions
- [ ] Add `GEMINI_API_KEY` in Vercel Project Settings only if Gemini features are wanted. Never commit the key.
- [ ] Wait for Vercel free deployment quota reset before retrying the PricePulse preview. Do not upgrade unless explicitly approved.
- [ ] Review and merge pull requests after checking their preview and CI.
- [ ] Select/approve a legitimate retailer price-data provider before enabling live tracking or Vercel Cron. Until then, HTTP 501 is intentional.

## Global safety checklist
- [x] No direct changes to `main` made by this maintenance session.
- [x] No force-push or history rewrite.
- [x] No repository/branch deletion or visibility changes.
- [x] No secret values committed or printed.
- [ ] Each repository must have a fresh maintenance branch before changes.
- [ ] Each PR must include verified test/build output, limitations, and deployment status.
