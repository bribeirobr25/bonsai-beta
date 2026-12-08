# Handover · read this first

**Last updated:** 8 December 2026.
**State:** the audit and the plan are done. **No fix has started.** The next
step is unit 1.0 of the plan, once the founder says go.

This file tells a new session (human or Claude) where things stand, what to
trust, and how to start. Update the "Where work stopped" section at the end of
every working session.

---

## 1. Read in this order

1. **This file.**
2. **`plans/2026-11-19-remediation-plan.md`**, sections 1 and 2 in full: the
   rules every unit follows, the definition of done, and the founder's
   decisions. Section 7 shows which units are done.
3. **`audits/2026-11-19-repository-audit.md`**, as each unit needs it. The
   plan cites it as "§4.2" and so on. §4 has the findings, §7 the order of
   work, §8 the founder's questions and answers.
4. **`AGENTS.md`**, for its engineering conventions, but **not** for its
   authority table (see section 2 below).

## 2. Where AGENTS.md is out of date

AGENTS.md was written for a set of documents that **does not exist**. The
founder confirmed on 19 November 2026 that if a document is not on this
machine or in the founder's GitHub, it does not exist. Phase 7 of the plan
rewrites AGENTS.md. Until then, these founder rulings override it:

| AGENTS.md says | What applies instead |
|---|---|
| Start at `docs/01-canon/README.md`; Strategy Canon v1.1.2, W7 v1.1.2, plan rev 3, 17 ADRs, the decision register | None of these exist. Do not look for them and **never recreate them**. The only strategy document is the Pre-MVP Canon v1.0 at `refs/pull/14/head` (`git fetch origin refs/pull/14/head`). The plan's section 2 holds the decisions. |
| Run `pnpm audit:unit` after every unit | It cannot run here (it needs the missing documents). The plan's definition of done (section 1) replaces it until Phase 7. The same applies to `check:adrs` and `check:scheduled-jobs`. |
| PR review before merge | **Claude merges its own pull requests** once CI and the definition of done pass, using merge commits (never squash), and reports each merge to the founder (plan section 2.2). |
| Free-tier rule lifted, no budget ceiling | **€0: free tiers only** (decision D7). |
| Consent copy is verbatim from `CONTENT-CONSENT-v0.3.md` | That file does not exist. From consent version 0.5 (unit 5.3) the source is `messages/*.json` plus `src/content/privacy.*.md`. |

Everything else in AGENTS.md still applies: RLS first, no service role to make
a query work, migrations in their own commit and applied with the Supabase
CLI, a test states a requirement, telemetry stays off (B-12), and the Next.js
note (read `node_modules/next/dist/docs/` before writing Next code).

## 3. How work is done

- **One unit per branch and pull request**, in the plan's order. The plan's
  section 1 rules and definition of done apply to every unit.
- **Git identity:** commit as `BAR <bar@users.noreply.github.com>` (author
  and committer), for example
  `git -c user.name="BAR" -c user.email="bar@users.noreply.github.com" commit`.
  This repository is public; keep personal details out of commits, pull
  requests and files.
- **Before unit 2.1** `main` is unprotected, but the units still go through
  pull requests. After 2.1, direct pushes are refused.
- **Report** after each merge: what changed, the counts, anything unexpected.
- **Something new found** while working becomes its own unit in the plan; it
  is not folded into the current one (plan rule 7).

## 4. Getting the local environment running

1. Start Docker. (It was not running on 8 December.)
2. `pnpm install`
3. `pnpm supabase start`. The CLI is a dev dependency at 2.116.0; there is no
   global install. Use `pnpm supabase ...`.
4. Create `.env.local` from `.env.example` and fill in the two keys from
   `pnpm supabase status`. No `.env.local` exists yet.
5. `pnpm db:reset`. This also removes the audit's leftover probe data.
6. Check the baseline (also in `.audit-baseline.json`):
   - `pnpm typecheck`, `pnpm lint`, `pnpm build`: clean
   - `pnpm test`: **84** passing
   - `pnpm test:rls`: **57** passing. **If it reports 0, Docker or the
     database is not up.** The suite skips itself and still exits green.
   - the seven gates: `check:service-role`, `check:data-egress`,
     `check:copy-claims`, `check:privacy-claims`, `check:analytics`,
     `check:environments`, `check:testability`
   - `check:adrs`, `check:scheduled-jobs`, `audit:unit` fail **by design**
     (section 2).

## 5. What only the founder can do

Claude cannot do these. Each is listed where the plan needs it:

| When | What |
|---|---|
| Before Phase 1 | Say **go**. |
| 2.1, 2.2 | Claude can change branch protection and merge settings with `gh api` (the logged-in account has `repo` scope), but asks before changing repository settings. |
| 8.4 | Create the Supabase Free project (Frankfurt), the Vercel Hobby project, and the DNS records for `bonsai-beta.breno-bar.com` and for Resend (SPF, DKIM). Set the production secrets. |
| 8.4b | Generate the backup key pair (`age`) and keep the private key. Only the public key goes into GitHub secrets. |
| 8.5 | Have participants ready (workshop, club, online communities) and confirm the launch date. |

## 6. Facts a new session would otherwise miss

- **The keep-alive cron uses the REST API** (`src/app/api/keepalive/route.ts:27`).
  Unit 3.0 must replace it before 3.1 turns the Data API off, or the cron
  fails silently.
- **No Server Action and no export route has a test.** The end-to-end suite
  (1.3) is the only guard on today's flow, so it must exist before Phase 3.
- **One RLS test is inverted on purpose** in 3.2 (`rls.integration.test.ts:559`).
- **The app is not deployed anywhere.** No production project, no users.
- **Re-check before relying on it** (three weeks have passed since the
  audit): `pnpm audit --prod` before Phase 4, and Supabase's free-tier pausing
  rule before 3.0. Supabase CLI 3.x is out; the project stays on 2.116.0
  unless a separate unit upgrades it.
- **Remote branches** `branch-1`, `public/phase-1` and `reviewing-data` exist
  on GitHub. No unit touches them.
- `OPEN-ITEMS-LEDGER.local.md` is on disk and still tracked; unit 2.3
  untracks it.

## 7. Where work stopped

**8 December 2026.** The plan is complete, reviewed and committed, with every
founder decision recorded. No unit has started. **Next:** when the founder
says go, start unit 1.0 (plan Phase 1) on a new branch.
