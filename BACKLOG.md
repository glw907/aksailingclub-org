# BACKLOG

> Project issue tracker, grouped by when work happens. `/log-issue` files an item and
> `standards:backlog-sweep` checks it against the code. Closed items are in `BACKLOG-ARCHIVE.md`.
>
> Every open item ends with one `Placement:` line that matches its section: `now`, `milestone
> <name>`, `on touch <path>`, `trigger <event>`, or `unplaced`. File a new item under `## Unplaced`
> unless its placement is plain, and number it past the highest id here and in the archive. Close
> an item by moving it to the top of `BACKLOG-ARCHIVE.md`.

## Now

Live defects, worked before the next milestone.

## Milestones

In the order they run. A milestone's spec sweeps its items at design.

## On touch

Each item fires when a task changes the path it names, or when the event it names happens.

## Unplaced

Swept first. Each sweep places these items or drops them.

- [ ] **#1** Admin screen redesign series (`admin-screen-passes`) `#initiative:asc-cutover` `#admin` *(2026-10-14)*
  The admin screens taken one at a time, each a full pass that opens with its own functional
  brainstorm. Shipped: Members, Classes, Events, Assets and asset requests, Email and Announce.
  Remaining: Settings (rides `season-rollover`), Committees (a light retrofit), and Money, later,
  once the table and form vocabulary exists. The apex cutover waits on this series (Geoff, 2026-08-22).
  Evidence: `docs/2026-07-20-admin-toolkit-catalog.md`.
  Placement: unplaced.
- [ ] **#2** Payments hardening and live smoke (`payments-live-smoke`) `#initiative:asc-cutover` `#data` *(2026-10-14)*
  A named cutover blocker. The hardening half is on dev (Turnstile on the public POSTs, the
  rate-limit layer, the smoke memo). Open, on Geoff's go: his before/after on dev, the sandbox
  dry-smoke, then the live charge, refund, and revert. Spec `docs/2026-07-15-payments-live-smoke-design.md`,
  plan `docs/plans/2026-07-15-payments-live-smoke.md`.
  Placement: unplaced.
- [ ] **#3** Go-live: apex cutover and MW retirement (`mw-cutover`) `#initiative:asc-cutover` `#infra` *(2026-10-14)*
  The final act: a fresh MW delta import, content pointed at the real join and renewal flows, the
  reminder cron re-enabled behind its blast guard, a fresh-context verification pass, Geoff's
  before/after, the apex flip, a two-week quiet soak, then the MW cancel and GCE retirement.
  Runbook: `docs/2026-07-15-mw-cutover-runbook.md`. Margin item: file Cloudflare's Email Sending
  Limit Increase form before cutover (200/day measured). Waits on #1 and #2.
  Placement: unplaced.
- [ ] **#13** Trim `CLAUDE.md` (12,869 bytes) `#improvement` `#site` `#initiative:workstation-refinement` *(2026-11-11)*
  Every session loads the whole file. This commit is local and unpushed: pushing `main` deploys the site, so it rides the next deploy.
  Placement: unplaced.
- [ ] **#4** Member directory brainstorm and pass (`member-directory`) `#feature` `#member-portal` *(2026-10-14)*
  The member-requested feature ranked first. Brainstormed 2026-07-17: spec
  `docs/2026-07-17-member-directory-design.md`, plan `docs/plans/2026-07-17-member-directory.md`.
  Opus-conducted, composed inside the portal design language.
  Placement: unplaced.
- [ ] **#5** Member waivers and digital signing (`member-waivers`) `#feature` `#member-portal` *(2026-10-14)*
  Liability, mooring, and storage releases, re-signed each season, with a typed-name signature
  record. Brainstormed 2026-07-17: spec `docs/2026-07-17-member-waivers-design.md`, plan
  `docs/plans/2026-07-17-member-waivers.md`. Two units: a Fable sitting for the legal drafts and
  signing UX, then an Opus build after the directory. The club's attorney is the legal gate.
  Placement: unplaced.
- [ ] **#6** Club notifications: announce-on-publish and SMS (`club-notifications`) `#feature` `#admin` *(2026-10-14)*
  The on-publish hook (cairn's `newlyPublishedEntries` seam) and an SMS channel: provider
  integration, A2P 10DLC registration (Geoff-attended, weeks of lead time), the STOP/HELP webhook,
  an SMS delivery log, and a portal Notifications row. Head-of-household by default with per-member
  opt-in. Groundwork: `docs/2026-08-25-email-announce-design.md`.
  Placement: unplaced.
- [ ] **#7** Fragments migration: the carry-forwards (`fragments-migration`) `#improvement` `#site` *(2026-10-14)*
  The developer seat shipped 2026-07-17 (site on `^0.87.0`, one of nine candidates converted,
  integrity and content-agreement tests in place). Two items stay open. First, the editor-seat
  probes E1-E8 run when ASC moves to `^0.88.0`, gated by `{ stage: 'probes', editor: true }`.
  Second, the drafted harvest in `docs/2026-07-17-fragments-harvest-findings.md` gets pasted into
  cairn-cms's friction log, then the staging file is deleted. Spec:
  `docs/2026-07-17-fragments-migration-design.md`.
  Placement: unplaced.
- [ ] **#8** Class management (`class-management`) `#feature` `#admin` *(2026-10-14)*
  In-season tooling: attendance and check-in, roster exports, instructor self-serve rosters
  (check-in writes only), and class-fee refunds through the ledger, following the club's refund
  policy. Not a cutover blocker. Needs a live brainstorm, not an unattended run.
  Placement: unplaced.
- [ ] **#9** Season rollover (`season-rollover`) `#feature` `#admin` *(2026-10-14)*
  The annual transition as one guarded, owner-only admin operation (preview, confirm, execute, with
  a per-season audit row): `current_season`, new class instances, the registration gate, renewal
  season assignment, seasonal storage re-up, the `waiver_text_version` review, and season-stamped
  copy. Precedent: the legacy ops `startNewSeason`. Needs a live brainstorm.
  Placement: unplaced.
- [ ] **#12** Make the CI visual-fidelity suite pass on main `#bug` `#site` *(2026-11-07)*
  The `ci` workflow fails on `main` (runs on 2026-10-15 and 2026-10-20 and on every PR since) in "Run the visual-fidelity suite": the dev server throws `CairnError: GITHUB_APP_PRIVATE_KEY_B64 is not configured` on every request. Give the suite a stub value for the variable, or stop the route that reads it from loading in the test build. Found by credential-hygiene pass C, whose two-line docs PR fails only this check.
  Placement: unplaced.
- [ ] **#10** Design propagation and continuing rounds (`design-propagation`) `#improvement` `#site` *(2026-10-14)*
  Page-by-page confirmation against the design contract, grouped by template kind, with the
  `.page-cta` rollout to its five queued pages, the posts and bulletins composition spec, and the
  polish backlog (`docs/2026-07-07-polish-backlog.md`). Ledger: `docs/design-benchmark/page-confirmations.md`.
  Placement: unplaced.
- [ ] **#11** QuickBooks Online integration (`qbo-integration`) `#feature` `#data` *(2026-10-14)*
  Sync ledger rows to QuickBooks: `qbo_ref`, entity mapping, OAuth and API plumbing. Phase 2,
  after the MW replacement program.
  Placement: unplaced.

## Won't do

