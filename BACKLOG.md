# Backlog

Real, finishable improvements — the daily agent picks ONE and ships it end-to-end.
Rules: check items off when done, add follow-ups you discover, never do two at once.
The pack's bar for NEW skills: the problem must be real and verified uncovered by
prominent existing skills (research first, write second) — see README.

Full history before 2026-12-01 lives in three archive files, split so each stays under the
single-`Read` size limit: `docs/backlog-archive-2026-q3.md` (2026-07-24 to 2026-09-30),
`docs/backlog-archive-2026-q4.md` (2026-10-01 to 2026-11-02), and
`docs/backlog-archive-2026-q4-part2.md` (2026-11-03 to 2026-11-30). This file keeps only the
rules above, any currently unchecked items, and the most recent dated section(s). When checking
whether a candidate was already researched and rejected/shipped, `grep` across this file and
all three archives.

## Drift-audit: `prefetch-guard` fact-check, due on schedule — nothing drifted (2027-01-02)

Git hygiene first: clone's `HEAD` was detached at `a6eece7` (2027-01-01's `mention-guard` drift-audit commit) while the local `main` branch ref was stale at `52d3980`, one commit behind. `git fetch origin main` confirmed `origin/main` was already at `a6eece7`, nothing unpushed; fixed with `git checkout main && git merge --ff-only origin/main` (clean fast-forward, no conflict) — same recurring detached-HEAD pattern nearly every prior round has hit. `python tools/validate.py` passed (`OK: 60 skills valid and consistent with README.`) before this round.

Confirmed zero unchecked items anywhere in this file (`grep -n '^- \[ \]' BACKLOG.md` → no matches). Per the due-dates queue left by 2027-01-01's round, `prefetch-guard` (shipped 2026-12-19) was due for its first re-audit ~2027-01-02 and flagged as next — picked it today, exactly on schedule.

Delegated independent re-verification of `prefetch-guard`'s four grounding citations (WorkOS Magic Link deprecation notice, Supabase `auth` repo GitHub issue #1214 + discussion #41618, two Microsoft Tech Community Safe Links threads, two Auth0 community-forum threads) to a subagent, instructed to check primary/vendor sources over secondary summaries and verify exact titles/wording, not just that each citation exists (kept its WebSearch/WebFetch output out of context). `workos.com`, `techcommunity.microsoft.com`, and `community.auth0.com` were all DNS-blocked for its direct `WebFetch` calls, the same recurring network restriction nearly every prior round has hit; it fell back to `WebSearch`'s cached-fetch snippets of those same hosts, and reached `github.com` directly. Three of four citations came back clean; the fourth — one of the two named Microsoft Tech Community thread titles — came back as "not found" after the subagent's targeted searches, flagged as possibly fabricated or mistitled. **Independently re-ran that one flagged point myself via `WebSearch` before accepting the subagent's verdict** (same method prior rounds used when a citation was flagged as unverified): a differently-worded query surfaced the thread directly — `techcommunity.microsoft.com/discussions/microsoftdefenderforoffice365/possible-major-problem-with-ms-defender-scanningclicking-links/3874918`, a July 2023 post whose real title, "Possible major problem with MS Defender scanning/clicking links??", matches the skill's quoted-in-lowercase, no-question-marks paraphrase (a title, not a verbatim quote) — and whose body describes exactly the claimed mechanism: the OP's "magic link" approval emails getting auto-opened by Defender, confirmed via IP logging, before the real recipient could click. The subagent's own search simply hadn't surfaced it. **All four held up clean — nothing drifted:**

- **WorkOS Magic Link deprecation** — REAL-AND-MATCHES. WorkOS's current docs (`workos.com/docs/magic-link`, `workos.com/docs/reference/magic-link`) mark Magic Link deprecated, citing "email clients and other security tools" opening and invalidating the link before the user clicks, and point integrators to Magic Auth (an emailed one-time code) instead — matches the skill's framing closely.
- **Supabase `auth` #1214 + discussion #41618** — REAL-AND-MATCHES, title verified verbatim by direct fetch of `github.com/supabase/auth/issues/1214`: "Magic Links are invalidated by corporate link scanning software," citing Barracuda/O365 scanning. Discussion `#41618` is titled "Magic links and password reset tokens consumed by email scanners in institutional environments" — exact match on "institutional environments" in the title (the discussion body itself paraphrases as "enterprise, university, and hospital environments," a detail worth knowing if ever quoting the body rather than the title, not a mismatch).
- **Microsoft Tech Community, "O365 URL scan/Safe Links impact to one-time URL"** — REAL-AND-MATCHES, found at `techcommunity.microsoft.com` (Nov 2019), title matches almost verbatim; a reply confirms Safe Links' scanner requests the link before the user does, consuming the one-time token.
- **Microsoft Tech Community, "possible major problem with MS Defender scanning/clicking links"** — REAL-AND-MATCHES on re-check (see above); initially came back not-found from the subagent's search pass alone.
- **Auth0 community forum, "Link protect" software breaks passwordless auth** — REAL-AND-MATCHES, found at `community.auth0.com/t/link-protect-software-breaks-passwordless-auth/60395`; describes Mimecast proxying emailed links and breaking passwordless sign-in.
- **Auth0 community forum, "Magic link OTP invalidated"** — REAL-AND-MATCHES, found at `community.auth0.com/t/magic-link-otp-invalidated/78243` (Feb 2022), title matches exactly; describes link-protection software consuming the token before the real click.

No change needed to `skills/prefetch-guard/SKILL.md`. `python tools/validate.py` → `OK: 60 skills valid and consistent with README.` (unchanged — this round touched no skill files, only `BACKLOG.md`).

Follow-up for the next run: with `prefetch-guard` checked off the due-dates list, `pool-guard` (shipped 2026-12-20) is due for its first re-audit ~2027-01-03 and is next. After that: `payout-guard` (re-audited 2026-12-21) due ~2027-01-04, `disconnect-guard` (re-audited 2026-12-23) due ~2027-01-06, `lockscreen-guard` (re-audited 2026-12-24) due ~2027-01-07, `elevate-guard` (re-audited 2026-12-25) due ~2027-01-08, `widget-guard` (shipped 2026-12-26) due for its first re-audit ~2027-01-09, `digest-guard` (re-audited 2026-12-27) due for its next re-audit ~2027-01-10, `email-guard` (re-audited 2026-12-28) due for its next re-audit ~2027-01-11, `revoke-guard` (re-audited 2026-12-29) due for its next re-audit ~2027-01-12, `subscription-guard` (re-audited 2026-12-30) due for its next re-audit ~2027-01-13, `recycle-guard` (re-audited 2026-12-31) due for its next re-audit ~2027-01-14, `mention-guard` (re-audited 2027-01-01) due for its next re-audit ~2027-01-15. `prefetch-guard` itself (re-audited today) rejoins the rotation ~2027-01-16. No unchecked new-skill candidates remain.

## Drift-audit: `mention-guard` fact-check, due on schedule — nothing drifted (2027-01-01)

Git hygiene first: `git fetch origin main` confirmed local `main` already matched `origin/main` at `52d3980` (2026-12-31's `recycle-guard` drift-audit commit) with a clean working tree — no detached-HEAD/stale-ref issue this round. `python tools/validate.py` passed (`OK: 60 skills valid and consistent with README.`) before this round.

Confirmed zero unchecked items anywhere in this file (`grep -n '^- \[ \]' BACKLOG.md` → no matches). Per the due-dates queue left by 2026-12-31's round, `mention-guard` (re-audited 2026-12-18) was due ~2027-01-01 and flagged as next — picked it today, exactly on schedule.

Delegated independent re-verification of `mention-guard`'s four grounding citations (Confluence CVE-2017-9505 / CONFSERVER-52560, Flarum CVE-2023-22488 / GHSA-8gcg-vwmw-rxj4, Mattermost CVE-2023-2792 / GHSA-9v8g-3666-2499, Mattermost CVE-2026-1629 / MMSA-2026-00580 / GHSA-f77j-wjfq-qgmp) to a subagent, instructed to check primary/vendor sources over secondary summaries and verify exact mechanism wording — and specifically to confirm the Confluence citation still carries the "never checked permission at all" framing a prior round (2026-12-18) corrected it to, not the older, wrong "revoked after having access" framing — not just that each citation exists (kept its WebSearch/WebFetch output out of context). `jira.atlassian.com`, `nvd.nist.gov`, `osv.dev`, and `mattermost.com` were all DNS-blocked in its sandbox, the same recurring network restriction nearly every prior round has hit; it fell back to GitHub's advisory pages (reachable directly) plus convergent secondary trackers (Tenable, Debian security tracker, MITRE CVE API metadata). **All four held up clean — nothing drifted:**

- **Confluence CVE-2017-9505** (CONFSERVER-52560) — REAL-AND-MATCHES. The GitHub-mirrored advisory (GHSA-rc74-f3xq-gqpx), carrying the vendor's own description, confirms Confluence "did not check if a user had permission to view a page when creating a workbox notification about new comments," so a user could watch a page and keep receiving new-comment notifications "after they started watching it" even without ever having view permission on the page — the "never checked permission at all" framing the 2026-12-18 round corrected this to, not the older revocation-timing story. Holds.
- **Flarum CVE-2023-22488** (GHSA-8gcg-vwmw-rxj4) — REAL-AND-MATCHES, quote verified verbatim by a direct fetch of GitHub's advisory page: "The notification-sending component does not check that the subject of the notification can be seen by the receiver" is word-for-word identical to the skill's quoted text, not a paraphrase presented as a quote.
- **Mattermost CVE-2023-2792** (GHSA-9v8g-3666-2499 / MMSA-2023-00161) — REAL-AND-MATCHES. The GHSA's title ("Mattermost fails to sanitize ephemeral error messages, allowing an attacker to obtain arbitrary message contents... by a specially crafted /groupmsg command," CWE-200) plus the CVE record's own title, "Ephemeral messages return private channel contents in permalink previews," together support the skill's claim exactly: a crafted ephemeral-message error leaking private-channel content through a permalink preview.
- **Mattermost CVE-2026-1629 / MMSA-2026-00580** (GHSA-f77j-wjfq-qgmp) — REAL-AND-MATCHES, near-verbatim. A direct fetch of GitHub's advisory page reads: "Mattermost versions 10.11.x <= 10.11.10 Fail to invalidate cached permalink preview data when a user loses channel access which allows the user to continue viewing private channel content via previously cached permalink previews until cache reset or relogin" — matches the skill's claim almost word-for-word.

No change needed to `skills/mention-guard/SKILL.md`. `python tools/validate.py` → `OK: 60 skills valid and consistent with README.` (unchanged — this round touched no skill files, only `BACKLOG.md`).

Follow-up for the next run: with `mention-guard` checked off the due-dates list, `prefetch-guard` (shipped 2026-12-19) is due for its first re-audit ~2027-01-02. After that: `pool-guard` (shipped 2026-12-20) due for its first re-audit ~2027-01-03, `payout-guard` (re-audited 2026-12-21) due ~2027-01-04, `disconnect-guard` (re-audited 2026-12-23) due ~2027-01-06, `lockscreen-guard` (re-audited 2026-12-24) due ~2027-01-07, `elevate-guard` (re-audited 2026-12-25) due ~2027-01-08, `widget-guard` (shipped 2026-12-26) due for its first re-audit ~2027-01-09, `digest-guard` (re-audited 2026-12-27) due for its next re-audit ~2027-01-10, `email-guard` (re-audited 2026-12-28) due for its next re-audit ~2027-01-11, `revoke-guard` (re-audited 2026-12-29) due for its next re-audit ~2027-01-12, `subscription-guard` (re-audited 2026-12-30) due for its next re-audit ~2027-01-13, `recycle-guard` (re-audited 2026-12-31) due for its next re-audit ~2027-01-14. `mention-guard` itself (re-audited today) rejoins the rotation ~2027-01-15. No unchecked new-skill candidates remain.

## Drift-audit: `recycle-guard` fact-check, due on schedule — found and fixed an overstated rate-limit claim (2026-12-31)

Git hygiene first: clone's `HEAD` was detached at `0b17b0b` (2026-12-30's `subscription-guard`
drift-audit commit) while the local `main` branch ref was stale at `dd95db5`, two commits behind.
`git fetch origin main` confirmed `origin/main` was already at `0b17b0b`, nothing unpushed; fixed
with `git checkout main && git merge --ff-only origin/main` (clean fast-forward, no conflict) —
same recurring detached-HEAD pattern nearly every prior round has hit. `python tools/validate.py`
passed (`OK: 60 skills valid and consistent with README.`) before this round.

Confirmed zero unchecked items anywhere in this file (`grep -n '^- \[ \]' BACKLOG.md` → no
matches). Per the due-dates queue left by 2026-12-30's round, `recycle-guard` (re-audited
2026-12-17) was due ~2026-12-31 and flagged as next — picked it today, exactly on schedule.

Delegated independent re-verification of `recycle-guard`'s single grounding citation (Lee &
Narayanan, "Security and Privacy Risks of Number Recycling at Mobile Carriers in the United
States," 2021 APWG eCrime, IEEE) to a subagent, instructed to check primary sources over
secondary summaries and verify every checkable numeric/methodology claim, not just that the
paper exists (kept its WebSearch/WebFetch output out of context). All direct fetches to the
primary source (`recyclednumbers.cs.princeton.edu`, `blog.citp.princeton.edu`, `docs.apwg.org`)
were DNS/network-blocked in the subagent's sandbox, so this rests on five-plus convergent
secondary sources (Princeton CITP blog via search snippets, Krebs on Security, Gizmodo, The
Hacker News, techxplore, APWG/IEEE proceedings metadata) rather than a direct PDF read — flagged
as the limiting factor on confidence, same caveat prior rounds have hit with blocked hosts.

- Paper's existence, authors, venue, publisher, sample size (259 numbers, T-Mobile and Verizon),
  and all three headline figures (215/259 confirmed recycled and vulnerable, 171/259 tied to
  existing accounts at popular websites, 100/259 tied to breach-dump credentials) —
  REAL-AND-MATCHES across every source checked, no drift.
- **The real drift:** the skill's closing sentence claimed the paper "found no rate limit on the
  carriers' own prepaid number-selection **and number-change** interfaces." Secondary sourcing
  (including the authors' own eCrime slides) shows that's only true of *browsing/selecting* which
  numbers are available — Verizon Prepaid's interface for actually *changing* to a new number
  caps that action at three per day. The skill had conflated "no limit on seeing what's
  available" with "no limit on taking one," which overstates the ease of the attack it's citing
  as grounding. Fixed `skills/recycle-guard/SKILL.md` line 10: reworded to say no rate limit on
  *browsing* available numbers, with an inline note that Verizon caps the separate act of
  changing to a new number at three per day, and changed "cycle through" to "browse through" to
  match the narrower claim. The paragraph's core point — that an attacker can cheaply check many
  just-recycled numbers against reverse-lookup services before committing to acquire one — needed
  no change, since browsing (the actually-unlimited step) is what that check depends on. The
  skill's Steps, Report, and Boundaries needed no change — only the one grounding sentence's
  rate-limit claim was imprecise. `python tools/validate.py` → `OK: 60 skills valid and
  consistent with README.` (unchanged count — this round touched no other skill files).

Follow-up for the next run: with `recycle-guard` checked off the due-dates list, `mention-guard`
(re-audited 2026-12-18) ~2027-01-01 is next. After that: `prefetch-guard` (shipped 2026-12-19)
due for its first re-audit ~2027-01-02, `pool-guard` (shipped 2026-12-20) due for its first
re-audit ~2027-01-03, `payout-guard` (re-audited 2026-12-21) due ~2027-01-04, `disconnect-guard`
(re-audited 2026-12-23) due ~2027-01-06, `lockscreen-guard` (re-audited 2026-12-24) due
~2027-01-07, `elevate-guard` (re-audited 2026-12-25) due ~2027-01-08, `widget-guard` (shipped
2026-12-26) due for its first re-audit ~2027-01-09, `digest-guard` (re-audited 2026-12-27) due
for its next re-audit ~2027-01-10, `email-guard` (re-audited 2026-12-28) due for its next
re-audit ~2027-01-11, `revoke-guard` (re-audited 2026-12-29) due for its next re-audit
~2027-01-12, `subscription-guard` (re-audited 2026-12-30) due for its next re-audit ~2027-01-13.
No unchecked new-skill candidates remain.

## Drift-audit: `subscription-guard` fact-check, due on schedule — found and fixed a mechanism-precision drift (2026-12-30)

Git hygiene first: clone's `HEAD` was detached at `b1b1015` (2026-12-29's `revoke-guard` drift-audit
commit) while the local `main` branch ref was stale at `dd95db5`, one commit behind. `git fetch
origin main` confirmed `origin/main` was already at `b1b1015`, nothing unpushed; fixed with `git
checkout main && git merge --ff-only origin/main` (clean fast-forward, no conflict) — same
recurring detached-HEAD pattern nearly every prior round has hit. `python tools/validate.py`
passed (`OK: 60 skills valid and consistent with README.`) before this round.

Confirmed zero unchecked items anywhere in this file (`grep -n '^- \[ \]' BACKLOG.md` → no
matches). Per the due-dates queue left by 2026-12-29's round, `subscription-guard` (re-audited
2026-12-16) was due ~2026-12-30 and flagged as next — picked it today, exactly on schedule.

Delegated independent re-verification of `subscription-guard`'s four grounding citations
(Strawberry GraphQL CVE-2026-35523 / GHSA-vpwc-v33q-mq89, Parse Server CVE-2026-32594, Neo4j
GraphQL library CVE-2026-5423 / GHSA-fcpg-3fw5-vc65, and GitLab HackerOne report #3049150) to a
subagent, instructed to check primary/vendor sources over secondary summaries and verify exact
CVE/GHSA number, CWE classification, mechanism, and fix version for each (kept its
WebSearch/WebFetch output out of context). Three held up clean; one needed tightening:

- **Strawberry GraphQL CVE-2026-35523 / GHSA-vpwc-v33q-mq89** — REAL-AND-MATCHES, directly
  fetched from `github.com/advisories`. Confirms the legacy `graphql-ws` handler doesn't verify a
  completed `connection_init` handshake before processing `start` messages, letting a client skip
  the `on_ws_connect` auth hook entirely, while `graphql-transport-ws` is unaffected — matching the
  skill's wording almost verbatim. CWE-306 assigned (not claimed by the skill, no conflict). Fix:
  0.312.3, as cited.
- **Parse Server CVE-2026-32594** — REAL-AND-MATCHES, directly fetched the backing GHSA
  (`GHSA-p2x3-8689-cwpg`). Confirms the subscription WebSocket endpoint bypassed the Express
  middleware chain (auth, introspection limits, complexity limits) and that the maintainers
  removed the unfinished feature rather than patch it — exactly as cited, including the
  "removed rather than patched" framing.
- **GitLab HackerOne #3049150 / CWE-201** — REAL-AND-MATCHES on everything checkable from primary
  sources: GitLab's own issue tracker (`gitlab-org/gitlab#526360`, fetched directly) confirms the
  mechanism (blocked users' `access_api` revocation is enforced only in the GraphQL HTTP
  controller, never in the ActionCable/WebSocket subscription path) and names the exact
  subscriptions cited (`issuableAssigneesUpdated`, `mergeRequestReviewersUpdated`,
  `ciPipelineStatusUpdated`). NVD/MITRE confirm CWE-201 and fix versions 18.3.6/18.4.4/18.5.2
  exactly. `hackerone.com/reports/3049150` itself was DNS-blocked in the subagent's sandbox, so the
  2025-11-14 closure date rests on plausibility (18.5.2 shipped 2025-11-12) rather than a direct
  read — the only unverifiable detail, and not one the skill leans on for its security claim.
- **Neo4j GraphQL library CVE-2026-5423 / GHSA-fcpg-3fw5-vc65** — REAL-BUT-MISMATCH on mechanism
  precision. `neo4j.com`'s own advisory was DNS-blocked in both the subagent's sandbox and my own
  independent re-check (`WebFetch` on `neo4j.com/security/CVE-2026-5423/` failed with
  `ENOTFOUND`), so this rests on convergent secondary sources (NVD, OSV, Rapid7, Feedly, INCIBE,
  OpenCVE) rather than a direct primary-page read — but they agree closely. The skill's prior
  wording, "a JWT passed through `connectionParams`... without verifying its signature," implies
  an encoded, signed token whose signature check was merely skipped. The actual mechanism is more
  specific: the library accepts a client-supplied, **already pre-decoded** JWT claims object
  (`sub`, `roles`, etc.) via `connectionParams` and trusts those claims without ever validating
  they came from a real signed token — CWE-302 (Authentication Bypass by Assumed-Immutable Data),
  not a skipped-signature-check bug in the way the old wording suggested. Fixed
  `skills/subscription-guard/SKILL.md` line 10: reworded the Neo4j sentence to describe a
  "client-supplied, already-decoded JWT claims object" trusted "without validating that they
  actually came from a signed, verified token," added the CWE-302 citation inline (the other three
  citations already carry their CWE/none-assigned status; this one didn't), and updated the
  closing "four different root causes" list from "no signature check" to "no check that claims
  were ever authenticated" so it matches the corrected mechanism. The skill's Steps, Report, and
  Boundaries needed no change — only the one grounding sentence's mechanism description was
  imprecise. `python tools/validate.py` → `OK: 60 skills valid and consistent with README.`
  (unchanged count — this round touched no other skill files).

Follow-up for the next run: with `subscription-guard` checked off the due-dates list,
`recycle-guard` (re-audited 2026-12-17) ~2026-12-31 is next. After that: `mention-guard`
(re-audited 2026-12-18) ~2027-01-01, `prefetch-guard` (shipped 2026-12-19) due for its first
re-audit ~2027-01-02, `pool-guard` (shipped 2026-12-20) due for its first re-audit ~2027-01-03,
`payout-guard` (re-audited 2026-12-21) due ~2027-01-04, `disconnect-guard` (re-audited
2026-12-23) due ~2027-01-06, `lockscreen-guard` (re-audited 2026-12-24) due ~2027-01-07,
`elevate-guard` (re-audited 2026-12-25) due ~2027-01-08, `widget-guard` (shipped 2026-12-26) due
for its first re-audit ~2027-01-09, `digest-guard` (re-audited 2026-12-27) due for its next
re-audit ~2027-01-10, `email-guard` (re-audited 2026-12-28) due for its next re-audit
~2027-01-11, `revoke-guard` (re-audited 2026-12-29) due for its next re-audit ~2027-01-12. No
unchecked new-skill candidates remain.

## Drift-audit: `revoke-guard` fact-check, due on schedule — found and fixed a CWE-attribution drift (2026-12-29)

Git hygiene first: `git status`/`git log --oneline -10` showed local `main` already matching
`origin/main` at `dd95db5` (2026-12-28's `email-guard` drift-audit commit) with a clean working
tree — no detached-HEAD/stale-ref issue this round. `python tools/validate.py` passed
(`OK: 60 skills valid and consistent with README.`) before this round.

Confirmed zero unchecked items anywhere in this file (`grep -n '^- \[ \]' BACKLOG.md` → no
matches). Per the due-dates queue left by 2026-12-28's round, `revoke-guard` (re-audited
2026-12-15) was due ~2026-12-29 and flagged as next — picked it today, exactly on schedule.

Delegated independent re-verification of `revoke-guard`'s three grounding citations (Suite
Numérique Docs CVE-2026-92800, Open WebUI GHSA-45m8-cpm2-3v65 / CVE-2026-44553, Outline
CVE-2025-68663 / GHSA-mx2c-3g2x-5m9m) to a subagent, instructed to check primary sources over
secondary summaries and verify exact CWE/mechanism wording, not just that each citation exists
(kept its WebSearch/WebFetch output out of context). It reached the primary GitHub Security
Advisory pages directly for the Open WebUI and Outline citations, and fell back to convergent
secondary trackers (VulnCheck, Rapid7, SentinelOne, OpenCVE) for the Suite Numérique Docs one
since `nvd.nist.gov`/`vulncheck.com` were DNS-blocked in its sandbox. It flagged the skill's
opening-sentence CWE claim as suspect and flagged the Outline "or in some cases even establish a
new one" clause as unverified from primary source. **Independently re-ran both flagged points
myself via `WebSearch`/`WebFetch` before editing anything** — `WebFetch` on
`github.com/advisories/GHSA-mx2c-3g2x-5m9m` and `securitylab.github.com` both failed from this
sandbox too (one 404, one DNS-blocked), so my own re-check also rests on convergent secondary
sourcing for Outline, not a direct primary-page read:

- **CVE-2026-92800** (Suite Numérique Docs, <5.4.1, CVSS 7.6) — REAL-AND-MATCHES. Independently
  confirmed via `WebSearch` (OpenCVE, SentinelOne converging): **CWE-613** (Insufficient Session
  Expiration), affected <5.4.1, mechanism matches the skill's framing — revoking parent-document
  access doesn't close already-open sub-document WebSocket sessions. No GHSA ID found for this
  CVE in either pass, consistent with VulnCheck being the listed CNA.
- **Open WebUI GHSA-45m8-cpm2-3v65 / CVE-2026-44553** — REAL-AND-MATCHES on mechanism, the
  subagent's direct fetch of GitHub's own advisory page confirms the `SESSION_POOL` cached-role
  detail almost verbatim. **GitHub's advisory assigns no CWE** ("No CWEs") — the skill's body
  text doesn't claim one for this citation specifically, only its opening sentence did (see
  below).
- **Outline CVE-2025-68663 / GHSA-mx2c-3g2x-5m9m** (<1.1.0) — REAL-AND-MATCHES, with one
  correction. The subagent's direct fetch of GitHub's advisory page found **CWE-287** (Improper
  Authentication), not the session-expiration framing the skill's opening sentence implied applies
  to all three citations. On the flagged "or in some cases even establish a new one" clause: my
  own independent `WebSearch` found it corroborated, not overstated — Tenable's description reads
  "allowing suspended users to maintain or **establish** real-time WebSocket connections," and a
  second independent search converged on "could keep or open real-time WebSocket connections" —
  so that clause needed no change.

**The real drift:** the skill's opening sentence claimed all three vulnerabilities shared "the
same root cause (CWE-613, insufficient session expiration)." That's only true of the Suite
Numérique Docs citation — Open WebUI's advisory assigns no CWE at all, and Outline's is CWE-287
(Improper Authentication), a related but distinct classification. Fixed
`skills/revoke-guard/SKILL.md` line 10: reworded the opening clause to "the same underlying gap
... even though each vendor classified it differently," and added each citation's own correct CWE
(or "no CWE assigned") inline at first mention, closing with "three different CWE labels, the
same gap" instead of implying one shared CWE. Checked for other places this claim is repeated
(`grep -rn "CWE-613\|CWE-287" skills/revoke-guard/SKILL.md examples/revoke-guard.md README.md
examples/README.md`) — only the one sentence in `SKILL.md` touches it. The skill's actual audit
Steps, Report, and Boundaries needed no change — only the grounding paragraph's CWE attribution
was wrong. `python tools/validate.py` → `OK: 60 skills valid and consistent with README.`
(unchanged — this round touched no other skill files.)

Follow-up for the next run: with `revoke-guard` checked off the due-dates list,
`subscription-guard` (re-audited 2026-12-16) ~2026-12-30 is next. After that: `recycle-guard`
(re-audited 2026-12-17) ~2026-12-31, `mention-guard` (re-audited 2026-12-18) ~2027-01-01,
`prefetch-guard` (shipped 2026-12-19) due for its first re-audit ~2027-01-02, `pool-guard`
(shipped 2026-12-20) due for its first re-audit ~2027-01-03, `payout-guard` (re-audited
2026-12-21) due ~2027-01-04, `disconnect-guard` (re-audited 2026-12-23) due ~2027-01-06,
`lockscreen-guard` (re-audited 2026-12-24) due ~2027-01-07, `elevate-guard` (re-audited
2026-12-25) due ~2027-01-08, `widget-guard` (shipped 2026-12-26) due for its first re-audit
~2027-01-09, `digest-guard` (re-audited 2026-12-27) due for its next re-audit ~2027-01-10,
`email-guard` (re-audited 2026-12-28) due for its next re-audit ~2027-01-11. No unchecked
new-skill candidates remain.

## Drift-audit: `email-guard` fact-check, due on schedule — nothing drifted (2026-12-28)

Git hygiene first: `git status`/`git log` showed local `main` already matching `origin/main` at
`81be7c5` (2026-12-27's `digest-guard` drift-audit commit) with a clean working tree — no
detached-HEAD/stale-ref issue this round. `python tools/validate.py` passed (`OK: 60 skills
valid and consistent with README.`) before this round.

Confirmed zero unchecked items anywhere in this file (`grep -n '^- \[ \]' BACKLOG.md` → no
matches). Per the due-dates queue left by 2026-12-27's round, `email-guard` (re-audited
2026-12-14) was due ~2026-12-28 and flagged as next — picked it today, exactly on schedule.

Delegated independent re-verification of `email-guard`'s two grounding citations (GitLab
CVE-2018-19580 / gitlab-org/gitlab-ce#39809, and Flowise GHSA-x39m-3393-3qp4) to a subagent,
instructed to check primary/vendor sources over secondary summaries and verify exact
CVE/GHSA numbers, CWE classification, mechanism, and fix versions, not just that each citation
exists (kept its WebSearch/WebFetch output out of context). **Both held up clean — nothing
drifted:**

- **CVE-2018-19580 / gitlab-org/gitlab-ce#39809** — REAL-AND-MATCHES. Direct fetches to
  `nvd.nist.gov` and `about.gitlab.com` were blocked (DNS/network-allowlist restriction), so the
  CVE number and fix versions rest on five convergent secondary trackers (Ubuntu, Debian
  security-tracker, CERT.hr, GCVE/CIRCL, Launchpad), all agreeing on fix versions
  11.5.1/11.4.8/11.3.11. Critically, the subagent *directly fetched the GitLab issue tracker
  itself* (`#39809`, titled "Provide email notification when a user changes their email
  address") for the one detail most likely to drift — the mechanism — and confirmed the reporter
  explicitly wanted notification sent to the **old** address specifically so an account owner
  could detect compromise, exactly the gap the skill names (not "no notification to the new
  address," a different and wrong claim it could have drifted into).
- **GHSA-x39m-3393-3qp4 (Flowise)** — REAL-AND-MATCHES, directly fetched from
  `github.com/advisories`. Title: "Flowise doesn't Prevent Bypass of Password Confirmation
  through Unverified Email Change" — a logged-in user can change the account email with no
  authentication step and no notification to the old address, matching the skill's claim nearly
  verbatim. CWE-306 and CWE-620 both confirmed exactly as cited. Patched in `flowise-ui` 3.0.10,
  exactly as cited. No CVE is assigned to this advisory, and the skill correctly cites only the
  GHSA, not a CVE.

No change needed to `skills/email-guard/SKILL.md`. `python tools/validate.py` → `OK: 60 skills
valid and consistent with README.` (unchanged — this round touched no skill files, only
`BACKLOG.md`).

Follow-up for the next run: with `email-guard` checked off the due-dates list, `revoke-guard`
(re-audited 2026-12-15) ~2026-12-29 is next. After that: `subscription-guard` (re-audited
2026-12-16) ~2026-12-30, `recycle-guard` (re-audited 2026-12-17) ~2026-12-31, `mention-guard`
(re-audited 2026-12-18) ~2027-01-01, `prefetch-guard` (shipped 2026-12-19) due for its first
re-audit ~2027-01-02, `pool-guard` (shipped 2026-12-20) due for its first re-audit ~2027-01-03,
`payout-guard` (re-audited 2026-12-21) due ~2027-01-04, `disconnect-guard` (re-audited
2026-12-23) due ~2027-01-06, `lockscreen-guard` (re-audited 2026-12-24) due ~2027-01-07,
`elevate-guard` (re-audited 2026-12-25) due ~2027-01-08, `widget-guard` (shipped 2026-12-26) due
for its first re-audit ~2027-01-09, `digest-guard` (re-audited 2026-12-27) due for its next
re-audit ~2027-01-10. No unchecked new-skill candidates remain.

## Drift-audit: `digest-guard` fact-check, due on schedule — nothing drifted (2026-12-27)

Git hygiene first: clone's `HEAD` was detached at `d7b4dc2` (2026-12-26's `widget-guard` commit)
while the local `main` branch ref was stale two commits behind at `c11d18d`. `git fetch origin
main` confirmed `origin/main` was already at `d7b4dc2`, nothing unpushed; fixed with `git
checkout main && git merge --ff-only origin/main` (clean fast-forward, no conflict) — same
recurring detached-HEAD pattern nearly every prior round has hit. `python tools/validate.py`
passed (`OK: 60 skills valid and consistent with README.`) before this round.

Confirmed zero unchecked items anywhere in this file (`grep -n '^- \[ \]' BACKLOG.md` → no
matches). Per the due-dates queue left by 2026-12-26's round, `digest-guard` (re-audited
2026-12-13) was due ~2026-12-27 and flagged as next — picked it today, exactly on schedule.

Delegated independent re-verification of `digest-guard`'s three grounding citations (Metabase
CVE-2023-23629, Metabase CVE-2023-23628, and the Splunk documentation claim that scheduled
reports/alerts run only as their owner with permission changes applying only to future runs) to
a subagent, instructed to check primary/vendor sources over secondary summaries and verify exact
mechanism and wording, not just that each citation exists (kept its WebSearch/WebFetch output out
of context). **All three held up clean — nothing drifted:**

- **CVE-2023-23629** — REAL-AND-MATCHES. Confirmed via NVD, Tenable, GitHub GHSA, and the
  Debian tracker. Mechanism matches exactly: a sandboxed (restricted) user can add themselves to
  a dashboard subscription created by a user with broader access and receive that creator's
  unfiltered data by email. Fixed in Metabase 0.43.7.1/0.44.6.1/0.45.2.1 (and the 1.4x.x
  equivalents).
- **CVE-2023-23628** — REAL-AND-MATCHES. Confirmed as a distinct companion advisory
  (GHSA-492f-qxr3-9rrv), same fix versions. Mechanism matches exactly: a sandboxed user viewing a
  dashboard subscription's settings can see the full recipient list another user built —
  precisely the "see who else was already subscribed" framing in the skill.
- **Splunk scheduled-report/alert ownership documentation** — REAL-AND-MATCHES. Direct
  `WebFetch` to `docs.splunk.com`/`help.splunk.com` was blocked (DNS/network-allowlist
  restriction), so this rests on convergent `WebSearch` snippets of the actual "Set report
  permissions"/alert-permissions pages across many Splunk versions (7.2.3 through 10.6) rather
  than a direct primary-source fetch — consistent across versions and query angles, giving
  reasonably high confidence. All three sub-claims hold: scheduled reports/alerts "can only run
  as Owner"/"with the permissions of their owner"; changing a schedule's permissions applies only
  to *future* generated jobs; and already-queued jobs keep their old grant until someone manually
  changes them through the job/Activity manager. The skill paraphrases rather than quotes
  verbatim, and the paraphrase is faithful.

No change needed to `skills/digest-guard/SKILL.md`. `python tools/validate.py` → `OK: 60 skills
valid and consistent with README.` (unchanged — this round touched no skill files, only
`BACKLOG.md`).

Follow-up for the next run: with `digest-guard` checked off the due-dates list, `email-guard`
(re-audited 2026-12-14) ~2026-12-28 is next. After that: `revoke-guard` (re-audited 2026-12-15)
~2026-12-29, `subscription-guard` (re-audited 2026-12-16) ~2026-12-30, `recycle-guard`
(re-audited 2026-12-17) ~2026-12-31, `mention-guard` (re-audited 2026-12-18) ~2027-01-01,
`prefetch-guard` (shipped 2026-12-19) due for its first re-audit ~2027-01-02, `pool-guard`
(shipped 2026-12-20) due for its first re-audit ~2027-01-03, `payout-guard` (re-audited
2026-12-21) due ~2027-01-04, `disconnect-guard` (re-audited 2026-12-23) due ~2027-01-06,
`lockscreen-guard` (re-audited 2026-12-24) due ~2027-01-07, `elevate-guard` (re-audited
2026-12-25) due ~2027-01-08, `widget-guard` (shipped 2026-12-26) due for its first re-audit
~2027-01-09. No unchecked new-skill candidates remain.

## Research pass: shipped `widget-guard` — home-screen/lock-screen widget stale-session content and widget-ID confused-deputy access (2026-12-26)

Git hygiene first: clone's `HEAD` was detached at `0c6eef7` (2026-12-25's `elevate-guard`
drift-audit commit) while the local `main` branch ref was stale one commit behind at `c11d18d`.
`git fetch origin main` confirmed `origin/main` was already at `0c6eef7`, nothing unpushed;
fixed with `git checkout main && git merge --ff-only origin/main` (clean fast-forward, no
conflict) — same recurring detached-HEAD pattern nearly every prior round has hit.
`python tools/validate.py` passed (`OK: 59 skills valid and consistent with README.`) before
this round.

Confirmed zero unchecked items anywhere in this file (`grep -n '^- \[ \]' BACKLOG.md` → no
matches). Per the due-dates queue left by 2026-12-25's round, the next drift-audit due is
`digest-guard` (re-audited 2026-12-13) ~2026-12-27 — due tomorrow, not today. Per process for
this state (no audit due today, no open candidates), ran a fresh novelty/research pass instead
of forcing a pick or inventing busywork.

Delegated to a subagent, instructed to read `CONTRIBUTING.md`, this file, and all three archives
in full first (~90+ prior daily rounds, ~160-200 already-decided topics) before trying
candidates, to avoid re-treading ground. It tried five: **four rejected** — MCP server OAuth
"confused deputy"/token passthrough (real and extremely well-grounded: FastMCP GHSA-c2jp-c369-7pvx,
FastMCP GitHubProvider CVE-2026-27124, LiteLLM MCP gateway CVE-2026-59822 in CISA's KEV catalog
as actively exploited, Anthropic's own MCP SDK flagged by Cato Networks CTRL and confirmed by
Anthropic, the MCP spec's own security-best-practices doc naming "token passthrough" by name —
but rejected on novelty: multiple prominent external skills name this exact mechanism verbatim,
including Tessl's `mcp-server-audit`, OWASP's `secure-agent-playbook` "MCP Server Security
Review" play, GitHub's `awesome-copilot` MCP-security-review entry, and a dedicated
`mcp-security-auditor` skill — not a partial overlap, squarely covered elsewhere), service-mesh
mTLS fail-open on cert-resolution failure (real per Istio's own CVE-2026-144418/CVE-2026-145240
bulletin, but single-vendor grounding and an infra/YAML-config audit shape that fits this pack's
"review the diff" style poorly — left open, not forced either way), static/reused IV in
application-level AES-CBC/GCM calls (real per CVE-2023-48053/CVE-2026-50210, but already a named
rule in every major SAST tool — CodeQL, Datadog's Kotlin rules, Fluid Attacks — a one-shot coding
mistake tooling already catches, not this pack's "correct-once, breaks-over-time" drift shape),
and QRLJacking/QR-login session hijacking (only OWASP wiki pages and security journalism, no
CVE/advisory/named incident with a fix — insufficient grounding, the same bar that's sunk several
prior candidates).

**One survived, and I independently re-verified and corrected its grounding myself via
`WebSearch`** rather than taking the subagent's report at face value — the mechanism: a
home-screen/lock-screen widget (Android `AppWidgetProvider`/`RemoteViews`, iOS/iPadOS WidgetKit
`TimelineProvider`) behaves like neither a screen inside the app (gated by the app's own auth
checks) nor a fully OS-protected surface — it's rendered by the launcher from data the app only
occasionally pushes into it, and on Android is addressed by a plain integer ID any other
co-installed app can also learn and hand to the app's own exported components. Two independent
failure modes recur: nothing forces a widget's rendered content to go stale when the
authenticated state behind it does (no refresh call wired into the logout path), and the widget's
own configuration/update entry point often trusts any caller-supplied widget ID with no check
that the caller actually owns that specific instance.

- **CVE-2026-44965** (Datadog's Android app, via HackerOne, fixed v545-5.9.2) — independently
  re-verified via `WebSearch` across NVD, INCIBE-CERT, SentinelOne, OpenCVE, and TheHackerWire,
  which converge on a materially more precise picture than the subagent's first pass reported:
  six App Widget configuration activities (NVD's list: `IncidentWidgetActivity`,
  `MonitorSavedViewWidgetActivity`, `OnCallShiftsWidgetActivity`, `OnCallPagesWidgetActivity`,
  `SloWidgetActivity`, `DashboardWidgetActivity`) exported with no permission guard — **CWE-926**
  (Improper Export of Android Application Components), not CWE-441 as the subagent first
  guessed. A zero-permission co-installed app can brute-force `EXTRA_APPWIDGET_ID` (small,
  sequential, OS-allocated integers) until one matches a widget on the victim's home screen.
  Critically, I caught and corrected an overstatement in the subagent's draft: the calling app
  **cannot** read the rendered session data programmatically through this bug alone — multiple
  convergent sources state the exposure is a visual side-channel (screen recording or an
  accessibility-service-abusing app), not a direct IPC data leak, contradicting one outlier
  tracker's "authentication bypass" framing. The skill is written to reflect this precisely: a
  confirmed confidentiality bug (adversary-forced disclosure onto screen), not an overstated
  "steals your session token" claim.
- **CVE-2025-32317** (Android 16, AOSP's own App Widget framework, September 2025 Android
  Security Bulletin, CVSS 5.5, local info disclosure, no extra privileges or user interaction) —
  independently re-verified via `WebSearch` (Tenable, Vulmon, OpenCVE, Shodan's CVE dashboard);
  direct `WebFetch` to `source.android.com` and `www.cve.org` was blocked (`ENOTFOUND`), the same
  network restriction nearly every prior round has hit, so this rests on convergent secondary
  sourcing. Confirms the same confused-deputy shape (**CWE-441**) exists inside Android's own
  platform code, separate from the Datadog app-level bug — proof that a current Android patch
  level doesn't retire this bug class, only the platform's own instance of it.
- **Apple's WidgetKit platform documentation** (corroborating, not a CVE): WidgetKit withholds
  live content behind a placeholder "until a user unlocks their device," specifically because
  widget content renders outside the app's access-controlled UI, and offers an opt-in stricter
  Data Protection class for sensitive content — confirming there's no default "clear this
  widget's data on logout" API, so an app that never explicitly reloads its widget timelines on
  logout keeps showing stale content once unlocked.

Checked novelty: `grep -rni "widget"` across this file and both archives returned zero prior
research or rejection on this topic in ~90+ rounds, and `grep -rni "widget"` across every shipped
`skills/*/SKILL.md` found nothing on point. Closest existing skills, and why this is distinct:
`push-guard` audits device-*token* lifecycle (plumbing to a push service), not a rendered,
continuously-visible OS surface with its own IPC-reachable configuration entry points;
`lockscreen-guard` audits whether a one-shot delivered *notification* participates in the OS's
lock-screen redaction mechanism, not a persistent surface the OS re-renders on its own schedule
with no equivalent built-in redaction API. External novelty search (WebSearch for widget-security
SKILL.md phrasings) found only generic widget-*building* skills (Tessl, Axiom, Flutter) and
automated audit-listing pages rating those for unrelated issues — none names this logout/
confused-deputy mechanism.

Added `skills/widget-guard/SKILL.md` and `examples/widget-guard.md`; wired into `README.md`'s
skills table, decision table, and Examples section (plus `examples/README.md`), and updated the
skill-count prose (fifty-nine → sixty, "59-skill"/"60-skill" in both the intro line and the
install-tip line). `python tools/validate.py` → `OK: 60 skills valid and consistent with
README.` No `BACKLOG.md` entry needed for the four rejected candidates beyond this summary — none
came close enough to be worth a longer standalone note.

Follow-up for the next run: with no unchecked candidates remaining, `digest-guard` (re-audited
2026-12-13) ~2026-12-27 is next on the drift-audit due-dates queue (due tomorrow). After that:
`email-guard` (re-audited 2026-12-14) ~2026-12-28, `revoke-guard` (re-audited 2026-12-15)
~2026-12-29, `subscription-guard` (re-audited 2026-12-16) ~2026-12-30, `recycle-guard`
(re-audited 2026-12-17) ~2026-12-31, `mention-guard` (re-audited 2026-12-18) ~2027-01-01,
`prefetch-guard` (shipped 2026-12-19) due for its first re-audit ~2027-01-02, `pool-guard`
(shipped 2026-12-20) due for its first re-audit ~2027-01-03, `payout-guard` (re-audited
2026-12-21) due ~2027-01-04, `disconnect-guard` (re-audited 2026-12-23) due ~2027-01-06,
`lockscreen-guard` (re-audited 2026-12-24) due ~2027-01-07, `elevate-guard` (re-audited
2026-12-25) due ~2027-01-08. `widget-guard` itself (shipped today) joins that rotation for its
first re-audit once it's old enough, roughly two weeks out.

## Drift-audit: `elevate-guard` fact-check, due on schedule — nothing drifted (2026-12-25)

Git status/log showed local `main` already matching `origin/main` at `c11d18d` (2026-12-24's `lockscreen-guard` drift-fix commit) with a clean working tree — no detached-HEAD/stale-ref issue this round. `python tools/validate.py` passed (`OK: 59 skills valid and consistent with README.`) before this round.

Confirmed zero unchecked items anywhere in this file (`grep -n '^- \[ \]' BACKLOG.md` → no matches). Per the due-dates queue left by 2026-12-24's round, `elevate-guard` (re-audited 2026-12-11) was due ~2026-12-25 and flagged as next — picked it today, exactly on schedule.

Delegated independent re-verification of `elevate-guard`'s two grounding citations (Devolutions Server CVE-2024-1764 / DEVO-2024-0002, and the AWS Security Blog post on JIT privileged access via Microsoft Entra PIM + IAM Identity Center) to a subagent, instructed to check primary/vendor sources over secondary summaries and verify exact CVE/CWE/dates/quoted wording, not just that each citation exists (kept its WebSearch/WebFetch output out of context). WebFetch to the primary hosts (devolutions.com, nvd.nist.gov, cveawg.mitre.org, tenable.com, aws.amazon.com) was blocked in the subagent's sandbox, so it verified via search-engine snippets of those same primary/vendor pages plus independent mirrors, cross-checked for consistency; I treat this as slightly weaker than a direct fetch but sufficient given the multi-mirror convergence. **Both held up clean — nothing drifted:**

- **CVE-2024-1764 / DEVO-2024-0002** — REAL-AND-MATCHES. NVD and Devolutions' own advisory confirm: improper privilege management (CWE-269) in Devolutions Server's JIT elevation module, published 2024-03-05, affecting 2023.3.14.0 and earlier, fixed in 2024.1.0. The advisory's own wording — "allows a user to continue using elevated privileges even after they have expired, under specific circumstances" — is a near-verbatim match to the skill's quoted phrasing (NVD's own paraphrase: "allows a user to continue using the elevated privilege even after the expiration under specific circumstances"), only trivial singular/plural variation.
- **AWS Security Blog, "Implementing just-in-time privileged access to AWS with Microsoft Entra and AWS IAM Identity Center"** — REAL-AND-MATCHES. The post exists at `aws.amazon.com/blogs/security/implementing-just-in-time-privileged-access-to-aws-with-microsoft-entra-and-aws-iam-identity-center/` and its limitations section states, essentially verbatim: "active sessions are not terminated when the Entra PIM activation maximum duration has been reached, so the permission set session duration needs to be set with that in mind" — an exact match to the skill's quoted claim. A June 2025 on-page correction note and a second, unrelated limitation (dynamic/on-prem-synced AD groups can't be used with Entra PIM) don't touch the cited claim.

No change needed to `skills/elevate-guard/SKILL.md`. `python tools/validate.py` → `OK: 59 skills valid and consistent with README.` (unchanged — this round touched no skill files, only `BACKLOG.md`).

Follow-up for the next run: with `elevate-guard` checked off the due-dates list, `digest-guard` (re-audited 2026-12-13) ~2026-12-27 is next. After that: `email-guard` (re-audited 2026-12-14) ~2026-12-28, `revoke-guard` (re-audited 2026-12-15) ~2026-12-29, `subscription-guard` (re-audited 2026-12-16) ~2026-12-30, `recycle-guard` (re-audited 2026-12-17) ~2026-12-31, `mention-guard` (re-audited 2026-12-18) ~2027-01-01, `prefetch-guard` (shipped 2026-12-19) due for its first re-audit ~2027-01-02, `pool-guard` (shipped 2026-12-20) due for its first re-audit ~2027-01-03, `payout-guard` (re-audited 2026-12-21) due ~2027-01-04, `disconnect-guard` (re-audited 2026-12-23) due ~2027-01-06, `lockscreen-guard` (re-audited 2026-12-24) due ~2027-01-07. No unchecked new-skill candidates remain.

## Drift-audit: `lockscreen-guard` fact-check, due on schedule — one drift found and fixed (2026-12-24)

Git status/log showed local `main` already matching `origin/main` at `91a676e` (2026-12-23's `disconnect-guard` drift-audit commit) with a clean working tree — no detached-HEAD/stale-ref issue this round. `python tools/validate.py` passed (`OK: 59 skills valid and consistent with README.`) before this round.

Confirmed zero unchecked items anywhere in this file (`grep -n '^- \[ \]' BACKLOG.md` → no matches). Per the due-dates queue left by 2026-12-23's round, `lockscreen-guard` (re-audited 2026-12-10) was due ~2026-12-24 and flagged as next — picked it today, exactly on schedule.

Delegated independent re-verification of `lockscreen-guard`'s six CVE citations (CVE-2020-0092, CVE-2026-0012, CVE-2025-22421, CVE-2026-28965, CVE-2014-4356, CVE-2015-7000) to a subagent, instructed to check primary sources over secondary summaries and scrutinize the two most recent/least-corroborated CVEs (CVE-2026-0012, CVE-2026-28965) hardest for hallucination risk (kept its WebSearch/WebFetch output out of context). All six primary hosts (nvd.nist.gov, source.android.com, support.apple.com, cveawg.mitre.org, vuldb.com, tenable.com) were unreachable from the subagent's sandbox (DNS/proxy blocked); it corroborated every CVE instead via multiple independent secondary mirrors (NVD/Android-bulletin/MITRE mirrors, Tenable, SentinelOne, INCIBE-CERT, VulDB, Rapid7, Wiz, cybersecurity-help.cz) that converged consistently across differently-worded queries.

**One drift found:** the skill claimed CVE-2020-0092 and CVE-2026-0012 were both rooted in `ExpandableNotificationRow.java`'s `setHideSensitive` handling and called them "the identical code path." CVE-2026-0012 is correctly in `ExpandableNotificationRow.java` (confirmed against NVD/MITRE/Tenable/SentinelOne/VulDB mirrors plus a source.android.com 2026-03-01 bulletin search snippet — not a hallucinated CVE despite being very recent). But CVE-2020-0092's `setHideSensitive` logic error is actually in **`NotificationStackScrollLayout.java`**, per consistent sourcing from INCIBE-CERT, the Aqua/NVD mirror, and cybersecurity-help.cz — a different class. The two CVEs share only the method name, not the file/class, so "identical code path" was false. Fixed `skills/lockscreen-guard/SKILL.md`'s opening citation sentence to name the correct file for each CVE and reframe the claim accurately: the same *kind* of `setHideSensitive` mistake recurring in a different class six years later, not the same code path. The other five citations held up clean:

- **CVE-2025-22421** — REAL-AND-MATCHES. `NotificationContentDescription.kt`'s `contentDescForNotification` content-description leak, April 2025 Android bulletin (A-338024220) — matches the skill's framing as a distinct surface from the `setVisibility`/`setPublicVersion` mechanism.
- **CVE-2026-28965** — REAL-AND-MATCHES. Apple advisory 127110, iOS/iPadOS 26.5 (2026-05-11): "A user may be able to view restricted content from the lock screen." Not hallucinated despite being very recent.
- **CVE-2014-4356** and **CVE-2015-7000** — both REAL-AND-MATCHES, consistent with NVD/Rapid7/Tenable descriptions of iOS lock-screen-preview-setting failures (text-message previews and Notification Center previews respectively).

`python tools/validate.py` → `OK: 59 skills valid and consistent with README.` (unchanged skill count — this round corrected one sentence in one existing skill file, no skill added or removed).

Follow-up for the next run: with `lockscreen-guard` checked off the due-dates list, `elevate-guard` (re-audited 2026-12-11) ~2026-12-25 is next. After that: `digest-guard` (re-audited 2026-12-13) ~2026-12-27, `email-guard` (re-audited 2026-12-14) ~2026-12-28, `revoke-guard` (re-audited 2026-12-15) ~2026-12-29, `subscription-guard` (re-audited 2026-12-16) ~2026-12-30, `recycle-guard` (re-audited 2026-12-17) ~2026-12-31, `mention-guard` (re-audited 2026-12-18) ~2027-01-01, `prefetch-guard` (shipped 2026-12-19) due for its first re-audit ~2027-01-02, `pool-guard` (shipped 2026-12-20) due for its first re-audit ~2027-01-03. `disconnect-guard` itself (re-audited 2026-12-23 in yesterday's round, clean) rejoins the rotation roughly two weeks out. No unchecked new-skill candidates remain. Separately, line 24 of `lockscreen-guard/SKILL.md` groups "CVE-2020-0092/CVE-2026-0012 and CVE-2025-22421" as showing "one code path in the same class" — that line makes a general statement about the audited bug *shape* (not a specific claim that those two CVEs share a class), so it wasn't touched this round, but a future round with spare budget could reread it for the same precision this round applied to line 10.

## Drift-audit: `disconnect-guard` fact-check, due on schedule — nothing drifted (2026-12-23)

Git hygiene first: clone's `HEAD` was detached at `037f0e9` (2026-12-22's `BACKLOG.md`-split commit) while the local `main` branch ref was stale one commit behind at `daa3e22`. `git fetch origin main` confirmed `origin/main` was already at `037f0e9`, nothing unpushed; fixed with `git checkout main && git merge --ff-only origin/main` (clean fast-forward, no conflict) — same recurring detached-HEAD pattern nearly every prior round has hit. `python tools/validate.py` passed (`OK: 59 skills valid and consistent with README.`) before this round.

Confirmed zero unchecked items anywhere in this file (`grep -n '^- \[ \]' BACKLOG.md` → no matches). Per the due-dates queue left by 2026-12-22's round, `disconnect-guard` (re-audited 2026-12-09) was due ~2026-12-23 and flagged as next — picked it today, exactly on schedule.

Delegated independent re-verification of `disconnect-guard`'s two grounding citations (Rocket.Chat CVE-2026-49277 / GHSA-39hg-492f-3c4f, OpenClaw CVE-2026-53830 / GHSA-275c-xpvc-jgfw) to a subagent, instructed to check primary/vendor advisory sources over secondary summaries and verify exact mechanism, fixed versions, and CWE — not just that each citation exists (kept its WebSearch/WebFetch output out of context). **Both held up clean — nothing drifted:**

- **Rocket.Chat CVE-2026-49277 / GHSA-39hg-492f-3c4f** — REAL-AND-MATCHES. The subagent fetched the vendor's own GitHub Security Advisory page directly, titled "OAuth access and refresh tokens remain valid after account deactivation" — mechanism matches exactly: deactivating a user only revokes Meteor login tokens, not the OAuth bearer-auth path or the refresh-token exchange, so a deactivated account can keep using a live access token and mint fresh ones from the refresh token. The fixed-version list (8.5.0/8.4.2/8.3.4/8.2.4/8.1.5/8.0.6/7.13.8/7.10.12) matched the vendor advisory exactly. One nuance, not a drift: GitHub's own advisory leaves CWE unclassified ("No CWEs"); CWE-613 is NVD's downstream classification, corroborated via several secondary sources quoting NVD/OSV data after nvd.nist.gov itself was network-blocked in the subagent's sandbox — the skill's CWE-613 attribution is correct as applied by NVD, just worth noting it's NVD's tag rather than the vendor's.
- **OpenClaw CVE-2026-53830 / GHSA-275c-xpvc-jgfw** — REAL-AND-MATCHES. Confirmed directly from GitHub's advisory page: Slack and Zalo webhook secrets could remain valid after a `secrets.reload` operation, so a caller holding the old secret could still pass signature verification during the stale window (affected `<= 2026.4.21`, fixed `2026.4.22`) — matches the skill's framing that writing the new secret and wiring verification to require it were two separate steps where only the first happened. GitHub also classifies this one CWE-613, consistent with (not contradicted by) the skill's framing.

No change needed to `skills/disconnect-guard/SKILL.md`. `python tools/validate.py` → `OK: 59 skills valid and consistent with README.` (unchanged — this round touched no skill files, only `BACKLOG.md`).

Follow-up for the next run: with `disconnect-guard` checked off the due-dates list, `lockscreen-guard` (re-audited 2026-12-10) ~2026-12-24 is next. After that: `elevate-guard` (re-audited 2026-12-11) ~2026-12-25, `digest-guard` (re-audited 2026-12-13) ~2026-12-27, `email-guard` (re-audited 2026-12-14) ~2026-12-28, `revoke-guard` (re-audited 2026-12-15) ~2026-12-29, `subscription-guard` (re-audited 2026-12-16) ~2026-12-30, `recycle-guard` (re-audited 2026-12-17) ~2026-12-31, `mention-guard` (re-audited 2026-12-18) ~2027-01-01, `prefetch-guard` (shipped 2026-12-19) due for its first re-audit ~2027-01-02, `pool-guard` (shipped 2026-12-20) due for its first re-audit ~2027-01-03. No unchecked new-skill candidates remain. Separately, worth a one-line optional footnote (not done this round, to keep the commit to exactly the audit performed): `disconnect-guard`'s SKILL.md cites CWE-613 for the Rocket.Chat CVE without noting it's NVD's classification rather than GitHub's own (GitHub's advisory leaves CWE unclassified) — not a drift, just an attribution nuance a future round could make more precise if it has spare budget.

## Maintenance: split `BACKLOG.md` again to clear the single-`Read` size limit (2026-12-22)

Git hygiene first: `git fetch origin main` confirmed local `main` already matched `origin/main`
at `daa3e22` (2026-12-21's `payout-guard` drift-audit commit) with a clean working tree — no
detached-HEAD/stale-ref issue this round. `python tools/validate.py` passed (`OK: 59 skills
valid and consistent with README.`) before this round.

Confirmed zero unchecked items anywhere in this file (`grep -n '^- \[ \]' BACKLOG.md` → no
matches). Per the due-dates queue left by 2026-12-21's round, the next drift-audit due is
`disconnect-guard` (re-audited 2026-12-09) ~2026-12-23 — due tomorrow, not today, and no
new-skill candidates are open either. 2026-12-21's round had separately flagged (and
2026-12-20's round implicitly re-created the same problem) that this file itself had grown to
~243KB — within a few KB of the 256KB limit that forced the original 2026-11-04 archive split —
and would truncate a single `Read` call again soon. With nothing else actionable today, treated
that flagged maintenance debt as this round's pick rather than forcing an audit a day early or
inventing busywork: smallest reviewable real change, zero research/network dependency, and it
directly unblocks every future round's "read the whole file before touching it" step.

Cut `BACKLOG.md` at the same boundary the queue already treats as "current" vs. "history": kept
every 2026-12-01-onward dated section (now the file's only content besides the rules), and
moved every 2026-11-03-through-2026-11-30 section verbatim into a new
`docs/backlog-archive-2026-q4-part2.md`, with a header matching the existing
`backlog-archive-2026-q4.md` (part 1) convention and cross-links to both siblings plus the Q3
archive. Verified byte-for-byte: `diff` of the pre-split file against the reassembled
(trimmed-BACKLOG + stripped-header-archive) content showed the only deltas were the intentional
top-of-file note update (two archives → three, date cutoff 2026-11-03 → 2026-12-01) and trailing
whitespace — no section dropped, rewritten, or duplicated. `BACKLOG.md` is now 512 lines / ~89KB
(was 2257 lines / ~243KB); the new archive is 1758 lines / ~149KB. Updated only the top-of-file
note's archive list and count ("two" → "three" archive files); the due-dates queue, rules, and
every dated section's own text are untouched. `python tools/validate.py` → `OK: 59 skills valid
and consistent with README.` (unchanged — this round touched no skill files, only `BACKLOG.md`
and the new archive). No README changes needed — `grep -n archive README.md` found no existing
reference to the archive files or their count to keep in sync.

Follow-up for the next run: due-dates queue is unchanged from 2026-12-21's round —
`disconnect-guard` (re-audited 2026-12-09) ~2026-12-23 is next (due tomorrow), then
`lockscreen-guard` (re-audited 2026-12-10) ~2026-12-24, `elevate-guard` (re-audited 2026-12-11)
~2026-12-25, `digest-guard` (re-audited 2026-12-13) ~2026-12-27, `email-guard` (re-audited
2026-12-14) ~2026-12-28, `revoke-guard` (re-audited 2026-12-15) ~2026-12-29,
`subscription-guard` (re-audited 2026-12-16) ~2026-12-30, `recycle-guard` (re-audited
2026-12-17) ~2026-12-31, `mention-guard` (re-audited 2026-12-18) ~2027-01-01, `prefetch-guard`
(shipped 2026-12-19) due for its first re-audit ~2027-01-02, `pool-guard` (shipped 2026-12-20)
due for its first re-audit ~2027-01-03. No unchecked new-skill candidates remain. This file will
need another split roughly every ~6 weeks at the current pace (one dated section per day,
~400-500 bytes/line average) — worth watching rather than waiting for it to hit the limit again.

## Drift-audit: `payout-guard` fact-check, due on schedule — nothing drifted (2026-12-21)

Git hygiene first: clone's `HEAD` was detached at `83d0906` (2026-12-20's `pool-guard` ship commit) while the local `main` branch ref was stale one commit behind at `068df2e`. `git fetch origin main` confirmed `origin/main` was already at `83d0906`, nothing unpushed; fixed with `git checkout main && git merge --ff-only origin/main` (clean fast-forward, no conflict) — same recurring detached-HEAD pattern nearly every prior round has hit. `python tools/validate.py` passed (`OK: 59 skills valid and consistent with README.`) before this round.

Confirmed zero unchecked items anywhere in this file (`grep -n '^- \[ \]' BACKLOG.md` → no matches). Per the due-dates queue left by 2026-12-20's round, `payout-guard` (re-audited 2026-12-07) was due ~2026-12-21 and flagged as next — picked it today, exactly on schedule.

Delegated independent re-verification of `payout-guard`'s two grounding citations (FBI IC3 PSA I-091019-PSA, Microsoft's Storm-2657 / "Payroll Pirate" campaign) to a subagent, instructed to check primary sources over secondary summaries and verify exact figures/mechanism, not just that each citation exists (kept its WebSearch/WebFetch output out of context). **Both held up clean — nothing drifted:**

- **FBI IC3 PSA I-091019-PSA** ("Business Email Compromise: The $26 Billion Scam," Sept 2019) — REAL-AND-MATCHES. `ic3.gov` was unreachable from the subagent's sandbox, so it corroborated via Proofpoint's direct quoting of the PSA; I independently re-ran the same check myself via `WebSearch` before accepting it, rather than trusting secondary-only sourcing on a citation already corrected once (2026-12-07's round fixed the dollar-loss-vs-volume framing of this exact figure). My own search converged on identical wording: "1,053 complaints reporting this BEC evolution of the payroll diversion scheme were filed with the IC3 between Jan. 1, 2018, and June 30, 2019," total reported loss "$8,323,354" (~$8.3M, matches), and "the dollar loss of direct deposit change requests increased more than 815 percent" in that window — confirming the skill's current "*dollar loss* ... rose more than 815%" framing is correct, not a volume claim. No drift from the 2026-12-07 correction.
- **Microsoft "Storm-2657" / "Payroll Pirate" campaign** (Oct 2025) — REAL-AND-MATCHES. The subagent fetched Microsoft's own Security Blog post directly (confirmed reachable this round, unlike several prior rounds' sandbox restrictions), corroborated by The Register, BleepingComputer, The Hacker News, ITPro, IT Brew, and TechRadar. Mechanism matches exactly: AiTM phishing of SSO/Exchange Online credentials against US university employees (active since March 2025), logging into Workday via the compromised session to redirect direct-deposit payments, then suppressing Workday's own "profile change" notification with an Exchange inbox rule created through that same compromised mailbox. The MFA detail the skill states — "some targeted accounts had no MFA at all, others had MFA that the AiTM proxy intercepted in real time" — matches Microsoft's blog precisely: it separately states some compromised accounts "did not have MFA enabled" and others had users "tricked into disclosing MFA codes via AiTM phishing links," two distinct populations, not one collapsed claim. Also confirmed the actor is correctly named Storm-2657, distinct from the later Storm-2755 campaign (Canadian employees, reported separately by Microsoft in April 2026) — the skill doesn't conflate the two.

No change needed to `skills/payout-guard/SKILL.md`. `python tools/validate.py` → `OK: 59 skills valid and consistent with README.` (unchanged — this round touched no skill files, only `BACKLOG.md`).

Follow-up for the next run: with `payout-guard` checked off the due-dates list, `disconnect-guard` (re-audited 2026-12-09) ~2026-12-23 is next. After that: `lockscreen-guard` (re-audited 2026-12-10) ~2026-12-24, `elevate-guard` (re-audited 2026-12-11) ~2026-12-25, `digest-guard` (re-audited 2026-12-13) ~2026-12-27, `email-guard` (re-audited 2026-12-14) ~2026-12-28, `revoke-guard` (re-audited 2026-12-15) ~2026-12-29, `subscription-guard` (re-audited 2026-12-16) ~2026-12-30, `recycle-guard` (re-audited 2026-12-17) ~2026-12-31, `mention-guard` (re-audited 2026-12-18) ~2027-01-01, `prefetch-guard` (shipped 2026-12-19) due for its first re-audit ~2027-01-02, `pool-guard` (shipped 2026-12-20) due for its first re-audit ~2027-01-03. No unchecked new-skill candidates remain. Separately, worth flagging for whoever next has research-pass budget to spare: this `BACKLOG.md` file itself (not an archive) is now long enough that a single `Read` call truncates it (2026-12-20's round left it at ~2243 lines covering every dated section back to 2026-11-03, the cutoff of the last archive split) — a future round with no audit due and no fresh candidate worth the full budget could split everything before, say, 2026-12-01 into a new `docs/backlog-archive-2026-q4-part2.md` the same way the 2026-11-03 split did, so this file stays within the single-`Read` size limit the top-of-file note already promises.

## Research pass: shipped `pool-guard` — Postgres RLS tenant isolation broken by connection-pool session reuse and plan-cache role-switch leakage (2026-12-20)

Git hygiene first: `git status`/`git log --oneline -10` showed local `main` already matching
`origin/main` at `068df2e` (2026-12-19's `prefetch-guard` ship commit) with a clean working
tree — no detached-HEAD/stale-ref issue this round. `python tools/validate.py` passed
(`OK: 58 skills valid and consistent with README.`) before this round.

Confirmed zero unchecked items anywhere in this file (`grep -n '^- \[ \]' BACKLOG.md` → no
matches). Per the due-dates queue left by 2026-12-19's round, the next drift-audit due is
`payout-guard` (re-audited 2026-12-07) ~2026-12-21 — 1 day out, due tomorrow rather than today.
Per process for this state (no audit due today, no open candidates), ran a fresh
novelty/research pass instead of forcing a pick or inventing busywork.

Delegated to a subagent, instructed to read this file plus both archives in full first before
trying candidates, to avoid re-treading ~90 prior rounds' worth of decided topics. It tried six:
**five rejected or left unresolved** — Lambda/serverless execution-context reuse leaking
cached tenant state across invocations (real per AWS's own docs and its Nov 2025 "Tenant
Isolation Mode" mitigation, but no CVE/named incident, and collapses into this pack's
already-saturated "multi-tenant data-isolation drift" rejection), web cache deception/unkeyed-
input cache poisoning (not pursued — one of the most heavily templated offensive-recon topics
already), mTLS service-mesh sidecar fail-open to plaintext on proxy crash (time-boxed out,
left open rather than rejected or confirmed), hybrid-app WebView JS-bridge reachable by
untrusted third-party content in the same WebView (not pursued, ran out of budget), and JWT
audience-confusion token replay across microservices (not pursued — this pack already has
13+ shipped auth/token-lifecycle skills, judged likely saturated without spending search
budget to confirm).

**One survived**, and I independently re-verified every citation myself via `WebSearch` before
treating it as settled — the mechanism: Postgres row-level security almost always depends on
session state (`SET app.tenant_id`, `SET ROLE`) read back by a `CREATE POLICY` clause, which
silently breaks under two related conditions: a connection pooler in transaction-mode pooling
(PgBouncer, PgCat) handing one tenant's backend connection to another tenant's next request
before a bare `SET` (not `SET LOCAL`) gets reset, or Postgres's own query-plan cache applying a
policy built under one role after the session switches roles.

- **CVE-2016-2193** — independently confirmed via `WebSearch` against PostgreSQL's own advisory
  page and Red Hat/Ubuntu trackers: a cached plan's row-security environment and planning user
  ID weren't reset when a session later ran as a different role; fixed in 9.5.2, the commit
  touching `plancache.c`.
- **CVE-2023-2455** ("Row security policies disregard user ID changes after inlining") —
  independently confirmed against `postgresql.org/support/security/CVE-2023-2455`: the 2016 fix
  missed a function-inlining case, letting a cached plan built under one role keep applying
  that role's policy after a `SET ROLE` switch; fixed 15.3/14.8/13.11/12.15/11.20.
  CVSS 4.2 (vendor's own score).
  verified via `WebSearch`-surfaced vendor advisory text.
- **CVE-2024-10976** — independently confirmed via `WebSearch`: the 2023 fix still missed
  subqueries, `WITH` queries, security-invoker views, and SQL-language functions referencing an
  RLS-protected table; fixed 17.1/16.5/15.9/14.14/13.17/12.21. Three advisories over eight years
  patching the same underlying shape, each closing only the specific code paths it checked.
- **PgCat CVE-2026-122268 / GHSA-5x27-h922-cq99** (published 2026-12-15, five days before this
  round) — independently confirmed via `WebSearch` against the OSV/vendor advisory text: certain
  client messages could end a session while it still held a backend connection, and PgCat could
  return that connection to the pool before cleanup finished — "the next client in the same
  database and user pool can inherit an open transaction and session state, including role
  settings," which the advisory states directly "could potentially expose or alter data in
  applications that depend on session settings for tenant isolation." Fixed 1.2.1.
- **PgBouncer's own documentation** — independently confirmed via `WebSearch` (the Citus
  engineering blog's worked example plus PgBouncer's own features page): transaction-mode
  pooling breaks any client expectation that session state, including a bare `SET`, survives
  past one transaction; the app is responsible for only using `SET LOCAL` for anything
  tenant-scoped, with no code-level guardrail that checks this held everywhere.

Checked novelty hard given how saturated this pack's multi-tenant/auth territory already is —
the subagent read three full external `SKILL.md` files closest by name
(`postgres-row-level-security`, which explicitly excludes pooling and defers to a separate
skill; `postgres-connection-pooling`, which treats `SET`-not-surviving-transaction-mode as a
correctness footgun only, never a security/isolation issue; and a `be-rls-tenant-isolation-guard`
that assumes `SET LOCAL` discipline is already correct and explicitly disclaims pooler-level or
plan-cache assurance) — none of the three connects pooling/plan-cache session reuse to the RLS
attack surface the CVEs above demonstrate it is. In-pack, this is distinct from the
already-rejected "CDC/logical-replication bypassing RLS" (different mechanism, rejected for lack
of grounding) and from the saturated generic "multi-tenant data-isolation drift" (app-level
tenant-boundary checks, not this DB-session mechanism) — no shipped skill or README rejected-topic
touches Postgres RLS, connection pooling, or query-plan caching at all.

Added `skills/pool-guard/SKILL.md` and `examples/pool-guard.md`; wired into `README.md`'s skills
table, decision table, Examples list, intro "survived" sentence, and skill-count mentions
(58→59, "fifty-eight"→"fifty-nine" in both the intro line and the install-tip line), and
`examples/README.md`. `python tools/validate.py` → `OK: 59 skills valid and consistent with
README.` Checked the one-directional cross-reference convention other recent skills follow
(`grep -rln "pool-guard" skills/*/SKILL.md` outside its own file returns nothing) and matched
it — this skill's own Boundaries section names `cipher-guard`, `rotation-guard`, and
`stale-guard`; none of theirs needs to name it back.

Follow-up for the next run: drift-audit due-dates queue unchanged from 2026-12-19's round —
`payout-guard` (re-audited 2026-12-07) ~2026-12-21 is next (due tomorrow), then `disconnect-guard`
(re-audited 2026-12-09) ~2026-12-23, `lockscreen-guard` (re-audited 2026-12-10) ~2026-12-24,
`elevate-guard` (re-audited 2026-12-11) ~2026-12-25, `digest-guard` (re-audited 2026-12-13)
~2026-12-27, `email-guard` (re-audited 2026-12-14) ~2026-12-28, `revoke-guard` (re-audited
2026-12-15) ~2026-12-29, `subscription-guard` (re-audited 2026-12-16) ~2026-12-30,
`recycle-guard` (re-audited 2026-12-17) ~2026-12-31, `mention-guard` (re-audited 2026-12-18)
~2027-01-01, `prefetch-guard` (shipped 2026-12-19) due for its first re-audit ~2027-01-02.
`pool-guard` itself joins the rotation once old enough (not yet — shipped today). Separately,
noticed while editing the README's intro "survived" sentence that it was never updated when
`prefetch-guard` shipped 2026-12-19 (the sentence jumped straight from `elevate-guard` to this
round's `pool-guard` clause, skipping prefetch-guard's) — left as-is rather than fixed in this
round to keep the commit to exactly what this round did; a future round should add
prefetch-guard's clause to that sentence (`validate.py` doesn't check this specific prose list,
only the skills/decision tables and skill-count digits/words, so it won't fail CI, but it's worth
fixing for consistency). The six candidates tried above shouldn't be re-tried without new
grounding evidence (mTLS sidecar fail-open and JWT audience-confusion remain genuinely open —
time-boxed out or unconfirmed, not rejected — so a future round could pick either up with a
proper budget rather than starting from scratch).

## Research pass: shipped `prefetch-guard` — a magic-link/password-reset single-use token burned by a corporate email-security scanner's auto-prefetch before the real user clicks (2026-12-19)

Git hygiene first: clone's `HEAD` was detached at `0fd60c2` (2026-12-18's `mention-guard` drift-audit commit) while the local `main` branch ref was stale one commit behind at `ce70971`. `git fetch origin main` confirmed `origin/main` was already at `0fd60c2`, nothing unpushed; fixed with `git checkout main && git merge --ff-only origin/main` (clean fast-forward, no conflict). `python tools/validate.py` passed (`OK: 57 skills valid and consistent with README.`) before this round.

Confirmed zero unchecked items anywhere in this file (`grep -n '^- \[ \]' BACKLOG.md` → no matches). Per the due-dates queue left by 2026-12-18's round, the next drift-audit due is `payout-guard` (re-audited 2026-12-07) ~2026-12-21 — 2 days out, too soon for today. Per process for this state (no audit due, no open candidates), ran a fresh novelty/research pass instead of forcing a pick or inventing busywork.

Delegated to a subagent, instructed to read this file plus both archives in full first (~90 prior daily rounds, ~160-200 already-decided topics) to avoid re-treading ground, then try several fresh candidate mechanics across domains, independently checking both grounding (real incidents/advisories, not hypotheticals) and novelty (not already covered in-pack or by a prominent external skill) before reporting anything as a survivor. It tried seven: **six rejected** — CDC/logical-replication bypassing RLS and field encryption (real mechanism, no actual incident/advisory found, same bar that's sunk similar candidates before), RepoJacking/stale dependency-and-Action-reference hijacking (real and well-grounded, but already covered in depth by an actively-maintained external skill, `antfu/skills` → `antfu-repo-security/SKILL.md`, which names this exact mechanic verbatim), passkey/WebAuthn synced-credential revocation across devices (no incident grounding beyond an inherent, documented protocol property; also drifts into this pack's already-closed "session/credential revocation completeness" topic), CI/CD branch-protection bypass via an alternate trigger path (same `antfu-repo-security` skill covers this by name too), Android Doze/App-Standby throttling background sync with no telemetry (real per Google's own docs, but 30+ external build-side skills already cover it and the audit-side shape collapses into this pack's own `job-warden` relocated to a mobile scheduler), and iOS App Clip/Android Instant App embedded API keys reaching full-account endpoints (plausible, but no documented incident specific to that surface, only an unrelated general study).

**One survived**, and I independently re-verified its grounding myself before treating it as settled — the subagent's WebFetch on `workos.com` had failed (sandbox network restriction), so I re-ran that specific claim and two others myself via `WebSearch` rather than taking the summary on faith:

- **WorkOS's own current docs mark its Magic Link product deprecated specifically for this reason** — independently confirmed via `WebSearch` (direct `WebFetch` on `workos.com` failed with `ENOTFOUND` from this sandbox, same recurring restriction prior rounds have hit): the docs state Magic Link isn't recommended because email clients and other security software visit the links and invalidate them before the real user can, and direct new integrations to Magic Auth (a one-time code, not a clickable link) instead. A vendor retiring a whole auth product over this, not a buried workaround.
- **Supabase's own `auth` repository has this filed as an open bug** — independently confirmed via `WebSearch`: GitHub issue #1214, titled "Magic Links are invalidated by corporate link scanning software," plus community discussion #41618 describing the identical failure "in institutional environments."
- **Microsoft's own Tech Community forum carries two long-running admin-reported threads** confirming Safe Links' prefetch as the actual mechanism — independently confirmed via `WebSearch`: "possible major problem with MS Defender scanning/clicking links" (thread 3874918) and "O365 URL scan/Safe Links impact to one-time URL" (thread 977132); one reply in that search specifically describes Safe Links issuing a HEAD request that consumes the token before the user's own GET arrives.
- **Auth0's community forum has the identical pattern reported against its own passwordless flow** — "Link protect software breaks passwordless auth" and "Magic link OTP invalidated" (thread 78243).
- Checked this wasn't a rehash of this pack's own already-closed "OTP/magic-link single-use and rate-limit correctness" topic (closed 2026-10-18 per the research-pass precedent the subagent found): that prior rejection was about resend/rate-limit hygiene between two human requests; this mechanic is a third-party automated system consuming the token before the first human request ever arrives — a different root cause, confirmed by re-reading that closed topic's own description in the archive before shipping this.

Added `skills/prefetch-guard/SKILL.md` and `examples/prefetch-guard.md`; wired into `README.md`'s skills table, decision table, Examples list, and intro skill-count sentences (57→58, "fifty-seven"→"fifty-eight" in both the intro line and the install-tip line), and `examples/README.md`. `python tools/validate.py` → `OK: 58 skills valid and consistent with README.` Checked the one-directional cross-reference convention other recent skills follow (`grep -rn "prefetch-guard" skills/*/SKILL.md` outside its own file returns nothing) and matched it — this skill's own Boundaries section names `email-guard`, `recycle-guard`, and `consent-guard`; none of theirs needs to name it back.

Follow-up for the next run: drift-audit due-dates queue unchanged from 2026-12-18's round — `payout-guard` (re-audited 2026-12-07) ~2026-12-21 is next, then `disconnect-guard` (re-audited 2026-12-09) ~2026-12-23, `lockscreen-guard` (re-audited 2026-12-10) ~2026-12-24, `elevate-guard` (re-audited 2026-12-11) ~2026-12-25, `digest-guard` (re-audited 2026-12-13) ~2026-12-27, `email-guard` (re-audited 2026-12-14) ~2026-12-28, `revoke-guard` (re-audited 2026-12-15) ~2026-12-29, `subscription-guard` (re-audited 2026-12-16) ~2026-12-30, `recycle-guard` (re-audited 2026-12-17) ~2026-12-31, `mention-guard` (re-audited 2026-12-18) due ~2027-01-01. `prefetch-guard` itself joins that rotation once it's old enough for a first re-audit (not yet — it shipped today). No unchecked new-skill candidates remain; the six rejected above shouldn't be re-tried without new grounding evidence, per this file's own standing practice.

## Drift-audit: `mention-guard` fact-check, due on schedule (due ~2026-12-18) — found and fixed a real citation drift (2026-12-18)

Git hygiene first: clone's `HEAD` was detached at `761b820` (2026-12-17's `recycle-guard` drift-audit commit) while the local `main` branch ref was stale one commit behind at `ce70971`. `git fetch origin main` confirmed `origin/main` was already at `761b820`, nothing unpushed; fixed with `git checkout main && git merge --ff-only origin/main` (clean fast-forward, no conflict). `python tools/validate.py` passed (`OK: 57 skills valid and consistent with README.`) before this round.

Confirmed zero unchecked items anywhere in this file (`grep -n '^- \[ \]' BACKLOG.md` → no matches). Per the due-dates queue left by 2026-12-17's round, `mention-guard` (re-audited 2026-12-04) was due ~2026-12-18 and flagged as next — picked it today, exactly on schedule.

Delegated independent re-verification of `mention-guard`'s four grounding citations (Confluence CVE-2017-9505, Flarum CVE-2023-22488, Mattermost CVE-2023-2792, Mattermost CVE-2026-1629 / MMSA-2026-00580) to a subagent, instructed to check primary sources over secondary summaries and verify exact mechanism wording, not just that each citation exists (kept its WebSearch/WebFetch output out of context). **Three held up clean; the fourth had a real, substantive causal-mechanism drift** — independently re-ran the flagged one myself via `WebSearch` before editing anything (`WebFetch` on `jira.atlassian.com` failed with `ENOTFOUND` in my own session too, confirming the sandbox's network restriction is session-wide, not subagent-specific, same pattern nearly every prior round has hit):

- **Confluence CVE-2017-9505** (CONFSERVER-52560) — **REAL-BUT-DRIFTED on the causal story.** The CVE and the general mechanism (the watch/comment-notification path never checks view permission) are real — confirmed via convergent WebSearch snippets of Atlassian's own ticket, since `jira.atlassian.com` was unreachable from this sandbox on both the subagent's attempt and my own independent one. But the skill's text framed it as a revocation story — "a user who started watching while they still had access kept getting notified after it was revoked" — which the primary wording does not support. Atlassian's own ticket text, confirmed independently by both the subagent and my own separate `WebSearch`: "An attacker who can login to Confluence could receive workbox notifications... for comments added to a page after they started watching it **even if they do not have permission to view the page itself**" — the actual gap is that view permission was never checked for watchers *at all*, not specifically that access was granted and later revoked. Notably, the "started watching before access later changed" framing the skill had misattributed to Confluence is actually a documented behavior of the *Flarum* citation instead (its advisory separately notes "users can bypass restrictions by subscribing to discussions before they become private") — so this wasn't an invented detail out of nowhere, just attached to the wrong one of the two citations.
- **Flarum CVE-2023-22488** (GHSA-8gcg-vwmw-rxj4) — REAL-AND-MATCHES. Confirmed directly on GitHub's own advisory page: the quoted sentence — "the notification-sending component does not check that the subject of the notification can be seen by the receiver" — is verbatim, not a paraphrase. CWE-862, affected <1.6.3, fixed 1.6.3.
- **Mattermost CVE-2023-2792** (GHSA-9v8g-3666-2499 / MMSA-2023-00161) — REAL-AND-MATCHES. Confirmed directly on GitHub's advisory page: "Mattermost fails to sanitize ephemeral error messages, allowing an attacker to obtain arbitrary message contents... by a specially crafted /groupmsg command." The CVE's own record title, "Ephemeral messages return private channel contents in permalink previews," confirms the permalink-preview framing the skill names (not spelled out in the short GHSA summary alone, but matching the CVE's own title). Fixed 7.1.10/7.8.5/7.9.4/7.10.1+.
- **Mattermost CVE-2026-1629 / MMSA-2026-00580** (GHSA-f77j-wjfq-qgmp) — REAL-AND-MATCHES. Confirmed directly on GitHub's advisory page: affected versions "fail to invalidate cached permalink preview data when a user loses channel access," and the exposure lasts "until cache reset or relogin" — a near-verbatim match for the skill's "until the cache was reset or the viewer logged in again." CWE-672, affected ≤10.11.10, fixed 10.11.11/11.4.0. Confirmed no TTL-based expiry is part of the actual bug mechanism (a shorter TTL appears elsewhere only as a suggested mitigation, not as how the flaw behaves) — the skill's "no TTL involved" framing holds.

Fixed in `skills/mention-guard/SKILL.md` (line 10, the only place in the skill touching this citation — checked via `grep -rn "CVE-2017-9505\|kept getting notified after it was revoked\|started watching while they still had access" skills/mention-guard/SKILL.md examples/mention-guard.md README.md examples/README.md`, no other file restates this specific framing; `examples/mention-guard.md`'s one reference to the CVE only names it by shape — "no permission check at all... fires off the event" — which already matches the corrected understanding and needed no change): "sent watch/comment notification content for a page the recipient could no longer view, because a user who started watching while they still had access kept getting notified after it was revoked — the notification path never re-checked" → "sent watch/comment notification content for a page to any logged-in user who started watching it, because the notification path never checked whether the recipient had view permission on the page at all — a user could watch and keep getting notified of new comments even if they never had access to the page in the first place." The skill's actual audit Steps and Boundaries needed no change — only the Confluence citation's causal framing was wrong. `python tools/validate.py` → `OK: 57 skills valid and consistent with README.` (skill count unchanged — citation correction, not a new or removed skill).

Follow-up for the next run: with `mention-guard` checked off the due-dates list, `payout-guard` (re-audited 2026-12-07) ~2026-12-21 is next. After that: `disconnect-guard` (re-audited 2026-12-09) ~2026-12-23, `lockscreen-guard` (re-audited 2026-12-10) ~2026-12-24, `elevate-guard` (re-audited 2026-12-11) ~2026-12-25, `digest-guard` (re-audited 2026-12-13) ~2026-12-27, `email-guard` (re-audited 2026-12-14) ~2026-12-28, `revoke-guard` (re-audited 2026-12-15) ~2026-12-29, `subscription-guard` (re-audited 2026-12-16) ~2026-12-30, `recycle-guard` (re-audited 2026-12-17) ~2026-12-31. No unchecked new-skill candidates remain.

## Drift-audit: `recycle-guard` fact-check, 1 day overdue (due ~2026-12-16) — found and fixed a real citation drift (2026-12-17)

Git hygiene first: `git status`/`git log --oneline -1` (local and `origin/main`) both showed `ce70971` (2026-12-16's `subscription-guard` fix) with a clean working tree — no detached-HEAD/stale-ref issue this round. `python tools/validate.py` passed (`OK: 57 skills valid and consistent with README.`) before this round.

Confirmed zero unchecked items anywhere in this file (`grep -n '^- \[ \]' BACKLOG.md` → no matches). Per the due-dates queue left by 2026-12-16's round, `recycle-guard` (re-audited 2026-12-02) was due ~2026-12-16 and flagged as next — picked it today, 1 day overdue.

Delegated independent re-verification of `recycle-guard`'s single grounding citation (Lee & Narayanan, Princeton, "Security and Privacy Risks of Number Recycling at Mobile Carriers," the 259-number T-Mobile/Verizon sample, the 215/100 figures, the no-rate-limit and BeenVerified/Intelius reverse-lookup claims) to a subagent, instructed to check primary sources (the paper itself, Princeton's own pages) over secondary summaries, kept its WebSearch/WebFetch output out of context. The subagent's sandbox had a blanket network restriction (every external host it tried, including a `en.wikipedia.org` control, failed to resolve) and it fell back to convergent WebSearch snippets. **Independently re-ran the same checks myself afterward** via `WebSearch` (not delegated) before editing anything — `WebFetch` on `recyclednumbers.cs.princeton.edu`, `blog.citp.princeton.edu`, and `thehackernews.com` all failed the same way in my own session (`ENOTFOUND`), confirming the restriction is session-wide, not subagent-specific — and found the paper genuinely drifted on two specifics, holds on two others:

- **Title and venue — REAL-BUT-DRIFTED (minor).** My own `WebSearch` independently confirmed the full title is *"Security and Privacy Risks of Number Recycling at Mobile Carriers in the United States"* (the skill's citation dropped "in the United States"), and the venue is the 2021 APWG Symposium on Electronic Crime Research (eCrime), with proceedings published by IEEE (DOI `10.1109/eCrime54498.2021.9738792`) — "IEEE eCrime 2021" collapses the sponsoring body (APWG) into the publisher (IEEE).
- **"215 (83%) ... vulnerable to account hijack or PII exposure through at least one online service" — REAL-BUT-DRIFTED (conflated figure).** Two independent `WebSearch` queries (mine and the subagent's) converged on the same correction: 215/259 is real, but it's the broader count of numbers vulnerable to *at least one of the three attacks the paper tested*. The narrower "tied to existing accounts at popular websites" figure — the actual account-hijack/PII-exposure mechanism the citation describes — is **171 of 259** (~66%), not 215. The citation had attached the 215 number to the 171 figure's description.
- **"100 of the 259" tied to breach-dump credentials — REAL-AND-MATCHES.** Both the subagent's sources and my own search converged on this figure unchanged.
- **No rate limit on carrier prepaid interfaces + BeenVerified/Intelius reverse-lookup — REAL-AND-MATCHES on the mechanism, but the trailing "before spending a dollar renting any of them" detail is unsupported.** Neither the subagent's search nor my own follow-up (`WebSearch` for carrier rate-limit/attacker-cost/BeenVerified/Intelius figures) turned up any source stating a $1 rental cost; the one cost figure either of us found (NYU IT Security, $2–$5/month to park a number) is a *subscriber* parking cost, not an attacker's per-number acquisition cost, and doesn't support "$1" either. Rather than swap in another unverified number, removed the specific dollar claim.

Fixed in `skills/recycle-guard/SKILL.md` (line 10, the only place in the skill touching this citation — checked via `grep -rn "215\|171\|259\|Narayanan\|BeenVerified\|Intelius" skills/recycle-guard/SKILL.md examples/recycle-guard.md README.md examples/README.md`, no other file restates these figures): title now includes "in the United States"; venue now reads "2021 APWG Symposium on Electronic Crime Research (eCrime), published by IEEE"; "215 (83%) were confirmed both recycled and vulnerable to account hijack or PII exposure..." → "215 (83%) were confirmed recycled and vulnerable to at least one of the three number-recycling attacks the paper tested, and within that, 171 of the 259 were specifically tied to existing accounts at popular websites — account hijack or PII exposure through at least one online service still bound to that number"; "before spending a dollar renting any of them" → "before acquiring any of them". The skill's actual audit Steps and Boundaries needed no change — only the citation's title, venue, and the 215-vs-171 figure attribution were wrong. `python tools/validate.py` → `OK: 57 skills valid and consistent with README.` (skill count unchanged — citation correction, not a new or removed skill).

Follow-up for the next run: with `recycle-guard` checked off the due-dates list, `mention-guard` (re-audited 2026-12-04) ~2026-12-18 is next. After that: `payout-guard` (re-audited 2026-12-07) ~2026-12-21, `disconnect-guard` (re-audited 2026-12-09) ~2026-12-23, `lockscreen-guard` (re-audited 2026-12-10) ~2026-12-24, `elevate-guard` (re-audited 2026-12-11) ~2026-12-25, `digest-guard` (re-audited 2026-12-13) ~2026-12-27, `email-guard` (re-audited 2026-12-14) ~2026-12-28, `revoke-guard` (re-audited 2026-12-15) ~2026-12-29, `subscription-guard` (re-audited 2026-12-16) ~2026-12-30. No unchecked new-skill candidates remain.

## Drift-audit: `subscription-guard` fact-check, 1 day overdue (due ~2026-12-15) — found and fixed a real citation drift (2026-12-16)

Git hygiene first: clone's `HEAD` was detached at `f8dbe2e` (2026-12-15's `revoke-guard` drift-audit commit) while the local `main` branch ref was stale 1 commit behind — same recurring detached-HEAD pattern prior rounds hit. `git fetch origin main` confirmed `origin/main` was already at `f8dbe2e`, nothing unpushed; fixed with `git checkout main && git merge --ff-only origin/main` (clean fast-forward, no conflict). `python tools/validate.py` passed (`OK: 57 skills valid and consistent with README.`) before this round.

Confirmed zero unchecked items anywhere in this file (`grep -n '^- \[ \]' BACKLOG.md` → no matches). Per the due-dates queue left by 2026-12-15's round, `subscription-guard` (re-audited 2026-12-01) was due ~2026-12-15 and flagged as next — picked it today, 1 day overdue (`recycle-guard`, also due today ~2026-12-16, is next after this).

Delegated independent re-verification of `subscription-guard`'s four grounding citations (Strawberry GraphQL CVE-2026-35523, Parse Server CVE-2026-32594, Neo4j GraphQL CVE-2026-5423, GitLab HackerOne #3049150) to a subagent (kept the WebSearch/WebFetch output out of context), instructed to check primary sources (GitHub Security Advisory pages, NVD) over secondary summaries and verify exact mechanism wording, not just that each citation exists. **Three held up clean; the fourth had a real, narrow drift on two specifics** — independently re-fetched the flagged advisory myself via `WebFetch` on `github.com/advisories/GHSA-rm4r-vwvw-vj67` directly before editing anything, same practice as prior rounds:

- **Strawberry GraphQL CVE-2026-35523** (GHSA-vpwc-v33q-mq89) — REAL-AND-MATCHES. Confirmed directly on GitHub's own advisory page: the legacy `graphql-ws` subprotocol handler "does not verify that a `connection_init` handshake has been completed before processing `start` (subscription) messages" — exactly the mechanism the skill describes as skipping the `on_ws_connect` auth hook. `graphql-transport-ws` is unaffected (gates on `connection_acknowledged`). Affected ≤0.312.2, fixed 0.312.3, CVSS 7.5, CWE-306.
- **Parse Server CVE-2026-32594** (GHSA-p2x3-8689-cwpg) — REAL-AND-MATCHES. Confirmed directly on GitHub's advisory page: the GraphQL subscription WebSocket endpoint "does not pass requests through the Express middleware chain," and the maintainers' fix was removing the feature entirely (the `createSubscriptions` method and the `subscriptions-transport-ws` dependency both dropped) rather than patching it — matches the skill's claim precisely. Fixed in 8.6.40 / 9.6.0-alpha.14.
- **Neo4j GraphQL library CVE-2026-5423** (GHSA-fcpg-3fw5-vc65) — REAL-AND-MATCHES. Confirmed directly on GitHub's advisory page: `@neo4j/graphql` <7.5.6 "fails to verify the authenticity of a client-supplied, pre-decoded JWT object" passed through subscription `connectionParams`, letting forged claims populate the resolver context used for authorization evaluation even with `features.authorization` configured — matches the skill's "even with authorization rules configured" framing exactly. CVSS 8.2 (v4.0), fixed 7.5.6 / 5.12.14.
- **GitLab HackerOne report #3049150** (GHSA-rm4r-vwvw-vj67 / CVE-2025-2615) — **REAL-BUT-DRIFTED on two specifics.** The core mechanism holds (blocking a user revokes the `access_api` policy GitLab's GraphQL HTTP controller checks, but subscriptions run over ActionCable/WebSocket and never pass through that controller, so a blocked user's still-valid PAT kept receiving live subscription updates). But the skill stated "fixed in GitLab 18.6, CWE-284" — independently re-fetched `github.com/advisories/GHSA-rm4r-vwvw-vj67` directly and confirmed the advisory actually lists **CWE-201** (Insertion of Sensitive Information Into Sent Data, not Improper Access Control) and fix versions **18.3.6, 18.4.4, and 18.5.2** (affected range 16.7 up to those) — there is no GitLab 18.6 fix for this CVE anywhere. `nvd.nist.gov`, `about.gitlab.com`, and `hackerone.com` were all unreachable from this sandbox; the correction rests on GitHub's own advisory page (primary) plus convergent secondary trackers (SentinelOne, Rapid7, Feedly, Tenable), not an NVD-direct read. The specific subscription field names the skill cites (`issuableAssigneesUpdated`, `ciPipelineStatusUpdated`) could not be independently confirmed or refuted against any source — plausible GitLab GraphQL type names, left unchanged since no evidence contradicts them.

Fixed in `skills/subscription-guard/SKILL.md` (line 10, the only place in the skill touching this citation — checked via `grep -rn "3049150\|CWE-284\|GitLab 18.6" skills/ examples/ README.md`, no other file restates these figures): "fixed in GitLab 18.6, CWE-284" → "fixed in GitLab 18.3.6/18.4.4/18.5.2, CWE-201". The skill's actual audit steps and Boundaries needed no change — only the citation's version/CWE detail was wrong. `python tools/validate.py` → `OK: 57 skills valid and consistent with README.` (skill count unchanged — citation correction, not a new or removed skill).

Follow-up for the next run: with `subscription-guard` checked off the due-dates list, `recycle-guard` (re-audited 2026-12-02) ~2026-12-16 is next and due today — pick that one next. After that: `mention-guard` (re-audited 2026-12-04) ~2026-12-18, `payout-guard` (re-audited 2026-12-07) ~2026-12-21, `disconnect-guard` (re-audited 2026-12-09) ~2026-12-23, `lockscreen-guard` (re-audited 2026-12-10) ~2026-12-24, `elevate-guard` (re-audited 2026-12-11) ~2026-12-25, `digest-guard` (re-audited 2026-12-13) ~2026-12-27, `email-guard` (re-audited 2026-12-14) ~2026-12-28, `revoke-guard` (re-audited 2026-12-15) ~2026-12-29. No unchecked new-skill candidates remain.

## Drift-audit: `revoke-guard` fact-check, due on schedule (2026-12-15)

Git hygiene first: `git status`/`git log --oneline -3` showed local `main` already matching `origin/main` at `b22c0fa` (2026-12-14's `email-guard` fix) with a clean working tree — no detached-HEAD/stale-ref issue this round. `python tools/validate.py` passed (`OK: 57 skills valid and consistent with README.`) before this round.

Confirmed zero unchecked items anywhere in this file (`grep -n '^- \[ \]' BACKLOG.md` → no matches). Per the due-dates queue left by 2026-12-14's round, `revoke-guard` (re-audited 2026-11-30) was due ~2026-12-14 and flagged as next — picked it today, exactly on schedule (one day later than the note's own estimate, but no overdue gap this round).

Delegated independent re-verification of `revoke-guard`'s three grounding citations (CVE-2026-92800 / Suite Numérique Docs, Open WebUI GHSA-45m8-cpm2-3v65 / CVE-2026-44553, Outline CVE-2025-68663 / GHSA-mx2c-3g2x-5m9m) to a subagent (kept the WebSearch/WebFetch output out of context), instructed to check primary sources over secondary summaries and verify exact mechanism wording, not just that each citation exists. **All three held up — nothing drifted:**

- **CVE-2026-92800** (Suite Numérique Docs <5.4.1, CWE-613) — REAL-AND-MATCHES. `nvd.nist.gov`, `vulncheck.com`, and several other trackers were unreachable from this sandbox, so this rests on convergent secondary sources (Rapid7, SentinelOne, OpenCVE) rather than a direct fetch — the same network gap prior rounds have hit. Rapid7's wording: "Docs before 5.4.1 fails to properly revoke websocket collaboration connections when access is revoked at parent documents... revoked users... retain real-time read and write access to nested sub-documents, because the server resets collaboration websocket rooms only for the document whose permissions changed [not its descendants]" — matches the skill's claim closely. Also confirmed directly that the `suitenumerique/docs` GitHub repo has no GHSA for this CVE (checked its advisories page directly), consistent with VulnCheck/NVD assigning it outside GHSA — so the skill's lack of a GHSA number here is correct, not a gap.
- **Open WebUI GHSA-45m8-cpm2-3v65 / CVE-2026-44553** — REAL-AND-MATCHES. Verified directly on GitHub's own advisory page. Confirmed the cached structure is literally named `SESSION_POOL`, that the heartbeat handler "refreshes only the last-seen timestamp, never the role," and that the collaborative-document handlers check the cached role rather than the database — matches the skill's framing almost verbatim. CVSS 8.1, affected ≤0.8.12, fixed 0.9.0.
- **Outline CVE-2025-68663 / GHSA-mx2c-3g2x-5m9m** — REAL-AND-MATCHES. Verified directly on GitHub's own advisory page: "Outline's WebSocket authentication lets suspended users keep or establish real-time WebSocket connections. They can then keep receiving sensitive operational updates after their account is suspended" — matches the skill's wording essentially word-for-word, including the "or in some cases even establish a new one" detail. One unchanged metadata note, not a drift: GitHub's own advisory page still shows "No known CVE" as of today, same gap a prior round (2026-11-30) already recorded — NVD/OSV/Tenable/Debian/GCVE all independently cross-link CVE-2025-68663 to it regardless.

No change needed to `skills/revoke-guard/SKILL.md`. `python tools/validate.py` → `OK: 57 skills valid and consistent with README.` (unchanged — this round touched no skill files, only `BACKLOG.md`).

Follow-up for the next run: with `revoke-guard` checked off the due-dates list, `subscription-guard` (re-audited 2026-12-01) ~2026-12-15 is next and due today — pick that one next. After that: `recycle-guard` (re-audited 2026-12-02) ~2026-12-16, `mention-guard` (re-audited 2026-12-04) ~2026-12-18, `payout-guard` (re-audited 2026-12-07) ~2026-12-21, `disconnect-guard` (re-audited 2026-12-09) ~2026-12-23, `lockscreen-guard` (re-audited 2026-12-10) ~2026-12-24, `elevate-guard` (re-audited 2026-12-11) ~2026-12-25, `digest-guard` (re-audited 2026-12-13) ~2026-12-27, `email-guard` (re-audited 2026-12-14) ~2026-12-28. No unchecked new-skill candidates remain.

## Drift-audit: `email-guard` fact-check, 3 days overdue (due ~2026-12-11, no run on 2026-12-11/12/13) — found and fixed a real citation drift (2026-12-14)

Git hygiene first: `git status` showed `HEAD` detached at `e95cc90` (2026-12-13's `digest-guard` drift-audit commit) while the local `main` branch ref was one commit behind — fixed with `git checkout main && git pull origin main` (clean fast-forward to `e95cc90`, nothing unpushed, same recurring pattern prior rounds hit). `python tools/validate.py` passed (`OK: 57 skills valid and consistent with README.`) before this round.

Confirmed zero unchecked items anywhere in this file (`grep -n '^- \[ \]' BACKLOG.md` → no matches). Per the due-dates queue left by 2026-12-13's round, `email-guard` (shipped 2026-11-27, last audited 2026-11-27) was due ~2026-12-11 and flagged as next — picked it today, 3 days overdue (ahead of `revoke-guard`, due today ~2026-12-14 but less overdue).

Delegated independent re-verification of `email-guard`'s two grounding citations (GitLab CVE-2018-19580/gitlab-ce#39809, Flowise GHSA-x39m-3393-3qp4) to a subagent (kept the WebSearch/WebFetch output out of context), instructed to check primary sources over secondary summaries and verify exact mechanism wording, not just that each citation exists. **One held up clean; the other had a real, substantive mechanism drift** — independently re-fetched the flagged advisory myself via `WebFetch` on `github.com/advisories/GHSA-x39m-3393-3qp4` directly before editing anything, same practice as prior rounds:

- **GitLab CVE-2018-19580** (gitlab-ce#39809) — REAL-AND-MATCHES. Confirmed directly on GitLab's own issue tracker (renamed gitlab-foss, same issue number preserved): "Provide email notification when a user changes their email address" — GitLab sent no notification to the *old* email address when the address changed. NVD/Ubuntu/Debian/VulDB converge verbatim on fix versions 11.5.1/11.4.8/11.3.11, matching the skill's citation exactly.
- **Flowise GHSA-x39m-3393-3qp4** — **REAL-BUT-DRIFTED on the mechanism.** The GHSA ID, CWE-306/CWE-620, CVSS 8.3, and fix version 3.0.10 all check out via a direct fetch of GitHub's own advisory page. But the skill described the bug as "let an unverified new address become the account's login/recovery address outright... because nothing downstream checks that the new address is reachable by anyone but the attacker" — a new-address-reachability framing. The advisory's own text says nothing about verifying the new address; its actual mechanism (confirmed by direct fetch, title: "Flowise doesn't Prevent Bypass of Password Confirmation through Unverified Email Change") is that an authenticated session can change the email with **no password re-confirmation and no notification to the old address** — the same two gaps this skill's own Step 1 and Step 2's first bullet already name, not the "new address not yet confirmed reachable" gap in Step 2's second bullet. The CVE-2025-71337 cross-reference (added in an earlier round) still holds — MITRE/NVD records it, GitHub's advisory page just hasn't synced the cross-link yet, a propagation lag, not a rejection.

Fixed in three spots, all in `skills/email-guard/SKILL.md` — checked via `grep -n "Flowise\|x39m-3393-3qp4" skills/email-guard/SKILL.md examples/email-guard.md README.md examples/README.md` for every place the citation is restated: the grounding paragraph (line 10) now describes the actual mechanism (no password re-confirmation, no old-address notification) instead of a reachability claim the advisory never makes; Step 2's second bullet (line 21) dropped the trailing "— the Flowise gap exactly," since that bullet's reachability-before-live-switch question isn't actually what Flowise's advisory demonstrates; the Report's BLOCK clause (line 29) dropped the same misattributed "(... the Flowise shape)" parenthetical. Also fixed `examples/email-guard.md` (line 42-43), whose Step 2 narration repeated the same "unverified new address goes live immediately" mischaracterization — now correctly frames Flowise as sharing GitLab's no-re-auth/no-old-address-notice shape rather than a distinct reachability gap. The skill's actual audit steps and Boundaries needed no change — Step 1 and Step 2's first bullet already cover exactly what Flowise's advisory demonstrates; only the citation's attribution was wrong. `python tools/validate.py` → `OK: 57 skills valid and consistent with README.` (skill count unchanged — citation correction, not a new or removed skill).

Follow-up for the next run: with `email-guard` checked off the due-dates list, `revoke-guard` (re-audited 2026-11-30) ~2026-12-14 is next, due today — pick that one next. After that: `subscription-guard` (re-audited 2026-12-01) ~2026-12-15, `recycle-guard` (re-audited 2026-12-02) ~2026-12-16, `mention-guard` (re-audited 2026-12-04) ~2026-12-18, `payout-guard` (re-audited 2026-12-07) ~2026-12-21, `disconnect-guard` (re-audited 2026-12-09) ~2026-12-23, `lockscreen-guard` (re-audited 2026-12-10) ~2026-12-24, `elevate-guard` (re-audited 2026-12-11) ~2026-12-25, `digest-guard` (re-audited 2026-12-13) ~2026-12-27. No unchecked new-skill candidates remain.

## Drift-audit: `digest-guard` fact-check, 3 days overdue (due ~2026-12-10, no run on 2026-12-10/11/12) — nothing drifted (2026-12-13)

Git hygiene first: `git status`/`git log --oneline -10` showed local `main` already matching `origin/main` at `fb3b4cb` (2026-12-11's `elevate-guard` fix) with a clean working tree — no detached-HEAD/stale-ref issue this round, unlike several prior rounds. `python tools/validate.py` passed (`OK: 57 skills valid and consistent with README.`) before this round. Note for whoever reviews run history: there are no commits dated 2026-12-12 and this round itself runs on 2026-12-13 — two routine days (2026-12-12, and apparently 2026-12-09's earlier gap had already pushed the queue around) look to have been skipped, the same recurring gap flagged by nearly every round in this file; `digest-guard`'s audit (due ~2026-12-10 per 2026-12-11's own follow-up note) is picked up 3 days late rather than on schedule.

Confirmed zero unchecked items anywhere in this file (`grep -n '^- \[ \]' BACKLOG.md` → no matches). Per the due-dates queue left by 2026-12-11's round, `digest-guard` (shipped 2026-11-12, last audited 2026-11-26) was due ~2026-12-10 and flagged as next — picked it today, 3 days overdue.

Delegated independent re-verification of `digest-guard`'s three grounding claims (Metabase CVE-2023-23629, the related CVE-2023-23628, and Splunk's own documentation on owner-run scheduled reports) to a subagent (kept the WebSearch/WebFetch output out of context), instructed to check primary sources over secondary summaries and verify exact mechanism wording, not just that each citation exists. **All three held up — nothing drifted:**

- **Metabase CVE-2023-23629** (GHSA-ch8f-hhq9-7gv5) — REAL-AND-MATCHES. Confirmed by fetching the GitHub Security Advisory directly: "users with fewer privileges who could view a dashboard were able to add themselves to a dashboard subscription" created "by someone with additional data privileges," and since subscriptions deliver data with the creator's permissions, "their email would then deliver data they were not authorized to see" — matches the skill's wording precisely. Affected below 0.43.7.1/1.43.7.1, 0.44.6.1/1.44.6.1, 0.45.2.1/1.45.2.1. Minor sourcing note not touching the skill's text: the GHSA itself lists "No CWEs," while third-party trackers independently map it to CWE-200.
- **Metabase CVE-2023-23628** (GHSA-492f-qxr3-9rrv) — REAL-AND-MATCHES. Published the same day as, and sharing the same affected/patched version set as, CVE-2023-23629. Advisory text: "Sandboxed users shouldn't be able to view data about other Metabase users anywhere in the Metabase application" — a sandboxed user opening a dashboard subscription's settings could see the recipient list another user had already added. Matches the skill's framing exactly, and the "related" characterization holds (same feature, same disclosure window, same patch set, filed as sibling CVEs).
- **Splunk documentation** (scheduled reports/alerts run only as owner; permission changes to an existing schedule apply only to future jobs, with already-queued jobs needing manual intervention through the job manager) — strongly corroborated but not independently fetched: `docs.splunk.com` and `help.splunk.com` both returned a sandbox network rejection ("this session's network settings don't allow this host") on direct `curl`/`WebFetch`. WebSearch independently and consistently surfaced matching wording across multiple Splunk Enterprise/Cloud doc versions (9.0 through 10.6): "Scheduled reports and alerts can only run as Owner," permission changes "apply only to future jobs generated by that scheduled report," and changing already-existing jobs requires going "through the job manager." No change needed, but recording the sourcing gap honestly per this pack's own standard.

No change needed to `skills/digest-guard/SKILL.md`. `python tools/validate.py` → `OK: 57 skills valid and consistent with README.` (unchanged — this round touched no skill files, only `BACKLOG.md`).

Follow-up for the next run: with `digest-guard` checked off the due-dates list, `email-guard` (2026-11-27, last audited 2026-11-27) ~2026-12-11 is next and already 2 days overdue — pick that one next. After that: `revoke-guard` (re-audited 2026-11-30) ~2026-12-14, `subscription-guard` (re-audited 2026-12-01) ~2026-12-15, `recycle-guard` (re-audited 2026-12-02) ~2026-12-16, `mention-guard` (re-audited 2026-12-04) ~2026-12-18, `payout-guard` (re-audited 2026-12-07) ~2026-12-21, `disconnect-guard` (re-audited 2026-12-09) ~2026-12-23, `lockscreen-guard` (re-audited 2026-12-10) ~2026-12-24, `elevate-guard` (re-audited 2026-12-11) ~2026-12-25. No unchecked new-skill candidates remain. If `docs.splunk.com`/`help.splunk.com` ever become reachable from this sandbox, a future round should re-verify the Splunk claim with a direct primary-page fetch rather than relying on WebSearch corroboration again.

## Drift-audit: `elevate-guard` fact-check, 2 days overdue (due ~2026-12-09, no run on 2026-12-09) — found and fixed a quote-wording drift (2026-12-11)

Git hygiene first: `git status`/`git log --oneline -5` showed local `main` detached at `eb7276b` (2026-12-10's `lockscreen-guard` drift-audit commit) while the local `main` branch ref was stale 2 commits behind at `4bd109c` — same recurring detached-HEAD pattern prior rounds hit. `git fetch origin main` confirmed `origin/main` was already at `eb7276b`, nothing unpushed; fixed with `git checkout main && git merge --ff-only origin/main` (clean fast-forward, no conflict). `python tools/validate.py` passed (`OK: 57 skills valid and consistent with README.`) before this round.

Confirmed zero unchecked items anywhere in this file (`grep -n '^- \[ \]' BACKLOG.md` → no matches). Per the due-dates queue left by 2026-12-10's round, `elevate-guard` (shipped 2026-11-25) was due ~2026-12-09 and flagged as next — picked it today, 2 days overdue (no run recorded on 2026-12-09).

Delegated independent re-verification of `elevate-guard`'s two grounding citations (Devolutions Server CVE-2024-1764/DEVO-2024-0002, AWS Security Blog's Entra PIM + IAM Identity Center JIT reference architecture) to a subagent (kept the WebSearch/WebFetch output out of context), instructed to check primary sources over secondary summaries and verify exact wording, not just that each citation exists. **One held up clean; the other had a real, narrow quote-wording drift** — independently re-ran the flagged one myself via WebSearch before editing anything, same practice as prior rounds:

- **AWS Security Blog** (Entra PIM + AWS IAM Identity Center JIT reference architecture, authored by Rodney Underkoffler, with a 2025-06-19 correction note on access-window timing) — REAL-AND-MATCHES. Two independent WebSearch queries converged on the identical clause "active sessions are not terminated when the Entra PIM activation maximum duration has been reached," matching the skill's quote. Documented by AWS itself, not a third-party researcher, matching the skill's framing.
- **Devolutions Server CVE-2024-1764 / DEVO-2024-0002** — **REAL-BUT-DRIFTED on the quote itself.** CVE ID, CWE-269, the 2024-03-05 publish date, affected versions (≤2023.3.14.0, fixed 2023.3.16.0+), and the underlying mechanism all check out via convergent secondary trackers (Tenable, PT Security, GCVE/CIRCL, OpenCVE). But the skill presented, in quotation marks as if verbatim, "allow a user to keep elevated privileges after they expire, under specific circumstances." Every independent source reached — including my own separate WebSearch pass — converges instead on: "allows a user to continue using the elevated privilege even after the expiration under specific circumstances." "Continue using ... after the expiration" and "keep ... after they expire" describe the same underlying bug but are not the same sentence; presenting the skill's paraphrase inside quotation marks overstated how literally it matched the advisory. `devolutions.net` and `nvd.nist.gov` were both unreachable from this sandbox (DNS resolution blocked, consistent with prior rounds' network restriction), so this rests on convergent secondary snippets rather than a direct fetch of the advisory page.

Fixed in `skills/elevate-guard/SKILL.md` (line 10, the only place in the skill touching this citation — checked via `grep -n "keep elevated\|continue using\|DEVO-2024-0002\|CVE-2024-1764" skills/elevate-guard/SKILL.md examples/elevate-guard.md README.md examples/README.md`, no other file restates the quote): the quoted text now reads "allow a user to continue using the elevated privilege even after the expiration under specific circumstances," matching the convergent secondary wording instead of the prior paraphrase-presented-as-verbatim. `python tools/validate.py` → `OK: 57 skills valid and consistent with README.` (skill count unchanged — citation wording correction, not a new or removed skill).

Follow-up for the next run: with `elevate-guard` checked off the due-dates list, `digest-guard` (2026-11-26) ~2026-12-10 is next and already 1 day overdue — pick that one next. After that: `email-guard` (2026-11-27) ~2026-12-11 (due today too, likely needing the same catch-up pass), `revoke-guard` (re-audited 2026-11-30) ~2026-12-14, `subscription-guard` (re-audited 2026-12-01) ~2026-12-15, `recycle-guard` (re-audited 2026-12-02) ~2026-12-16, `mention-guard` (re-audited 2026-12-04) ~2026-12-18, `payout-guard` (re-audited 2026-12-07) ~2026-12-21, `disconnect-guard` (re-audited 2026-12-09) ~2026-12-23, `lockscreen-guard` (re-audited 2026-12-10) ~2026-12-24. No unchecked new-skill candidates remain. Same recurring gap flagged by the last several rounds: 2026-12-09 (today's catch-up day) again shows no run — if this keeps recurring, the scheduled-task configuration itself is worth checking rather than just continuing to absorb the backlog into later catch-up rounds.

## Drift-audit: `lockscreen-guard` fact-check, 2 days overdue (due ~2026-12-08, no run on 2026-12-08/09) — nothing drifted (2026-12-10)

Git hygiene first: clone's `HEAD` was detached at `c54e178` (2026-12-09's `disconnect-guard` drift-audit commit) while the local `main` ref was stale at `4bd109c`, one commit behind. `git fetch origin main` confirmed `origin/main` was already at `c54e178`, nothing unpushed; fixed with `git checkout main && git merge --ff-only c54e178` (clean fast-forward, no conflict, nothing to push for that step alone). `python tools/validate.py` passed (`OK: 57 skills valid and consistent with README.`) before this round.

Confirmed zero unchecked items anywhere in this file (`grep -n '^- \[ \]' BACKLOG.md` → no matches). Per the due-dates queue left by 2026-12-09's round, `lockscreen-guard` (shipped 2026-11-24) was due ~2026-12-08 and already flagged as the pick for "next" rather than treated as cleared by that round's `disconnect-guard` catch-up — picked it today, 2 days overdue.

Delegated independent re-verification of two of `lockscreen-guard`'s six grounding CVEs to a subagent (kept the WebSearch output out of context), instructed to check primary sources over secondary summaries; scoped to **CVE-2026-0012** and **CVE-2025-22421** since the other four (CVE-2020-0092, CVE-2026-28965, CVE-2014-4356, CVE-2015-7000) were independently re-verified in the 2026-11-23/24 rounds that shipped the skill and aren't due for re-check yet under this pack's rotation. **Both held up — nothing drifted**, though this round's sandbox had a wider network restriction than usual worth recording honestly:

- **CVE-2026-0012** — REAL-AND-MATCHES. NVD: published 2026-03-02, CVSS 6.2 Medium, local information disclosure. Bulletin text (converged across VulDB/Enginsight/OffSeq mirrors): "In `setHideSensitive` of `ExpandableNotificationRow.java`, there is a possible contact name leak due to a logic error in the code" — affected Android 14.0/15.0/16.0, fixed in the March 2026 Android Security Bulletin. Matches the skill's claim exactly on file, function, versions, and fix bulletin.
- **CVE-2025-22421** — REAL-AND-MATCHES. NVD: published 2025-09-02, CVSS 5.5 Medium. Bulletin text: "In `contentDescForNotification` of `NotificationContentDescription.kt`, there is a possible notification content leak through the lockscreen due to a logic error in the code." The skill's framing ("a different surface within the same OS leaking through a path the main visibility check never covered") is an accurate mechanistic gloss — `contentDescForNotification` is the accessibility content-description generator, a code path genuinely separate from `setVisibility(VISIBILITY_PRIVATE)`/`setPublicVersion()` — but it's the skill's own interpretive synthesis rather than a verbatim bulletin sentence, worth flagging as a soft spot though not a factual error.
- **Sandbox caveat:** this round's subagent reported `WebFetch` couldn't resolve *any* external host (including `nvd.nist.gov`, `source.android.com`, and even `google.com`) — a blanket restriction, not a per-site block like prior rounds hit. Both conclusions above rest entirely on WebSearch-synthesized snippets converging across 6+ independent mirrors quoting identical NVD/bulletin template wording, not a direct primary-page fetch. Worth a future round re-attempting direct fetches of `nvd.nist.gov`/`source.android.com` if sandbox network access differs.

No change needed to `skills/lockscreen-guard/SKILL.md`. `python tools/validate.py` → `OK: 57 skills valid and consistent with README.` (unchanged — this round touched no skill files, only `BACKLOG.md`).

Follow-up for the next run: with `lockscreen-guard` checked off the due-dates list, `elevate-guard` (2026-11-25) ~2026-12-09 is next and already 1 day overdue — pick that one next. After that: `digest-guard` (2026-11-26) ~2026-12-10 (due today too, so may need picking up in the same catch-up pass as `elevate-guard`), `email-guard` (2026-11-27) ~2026-12-11, `revoke-guard` (re-audited 2026-11-30) ~2026-12-14, `subscription-guard` (re-audited 2026-12-01) ~2026-12-15, `recycle-guard` (re-audited 2026-12-02) ~2026-12-16, `mention-guard` (re-audited 2026-12-04) ~2026-12-18, `payout-guard` (re-audited 2026-12-07) ~2026-12-21, `disconnect-guard` (re-audited 2026-12-09) ~2026-12-23. No unchecked new-skill candidates remain. Same recurring gap flagged by the last several rounds: another day (2026-12-08 or 2026-12-09, depending which this round's `lockscreen-guard`/`disconnect-guard` ordering implies was skipped) appears to have gone unrun — if this keeps recurring, the scheduled-task configuration itself is worth checking rather than just continuing to absorb the backlog into later catch-up rounds.

## Drift-audit: `disconnect-guard` fact-check, 3 days overdue (due ~2026-12-06, no run on 2026-12-08) — nothing drifted (2026-12-09)

Git hygiene first: `git status`/`git log --oneline -3` showed local `main` already matching `origin/main` at `4bd109c` (2026-12-07's `payout-guard` fix) with a clean working tree — `git fetch origin main` confirmed no divergence either direction. `python tools/validate.py` passed (`OK: 57 skills valid and consistent with README.`) before this round. Note for whoever reviews run history: there's no commit dated 2026-12-08 — this routine looks like it didn't run (or produced nothing) that day, so `disconnect-guard`'s drift-audit (due ~2026-12-06 per 2026-12-07's own follow-up note) is picked up 3 days late rather than on schedule, same recurring gap the 2026-12-07 round itself flagged.

Confirmed zero unchecked items anywhere in this file (`grep -n '^- \[ \]' BACKLOG.md` → no matches). Per the due-dates queue left by 2026-12-07's round, the earliest-due audit was `disconnect-guard` (shipped 2026-11-22) ~2026-12-06, with `lockscreen-guard` (2026-11-24) ~2026-12-08 and `elevate-guard` (2026-11-25) ~2026-12-09 also now due or overdue; picked `disconnect-guard` as the most-overdue of the three.

Delegated independent re-verification of `disconnect-guard`'s two grounding citations to a subagent (kept the WebSearch/WebFetch output out of context), instructed to check primary sources over secondary summaries. **Both held up — nothing in the skill text needs correction, only two minor sourcing nuances worth recording:**

- **Rocket.Chat CVE-2026-49277 (GHSA-39hg-492f-3c4f)** — REAL-AND-MATCHES. Confirmed by fetching the repo-scoped GHSA page directly (`github.com/RocketChat/Rocket.Chat/security/advisories/GHSA-39hg-492f-3c4f`; the generic `github.com/advisories/...` path 404'd from the sandbox, a GitHub indexing quirk, not evidence against the citation). Advisory's own wording: "Deactivation revokes only Meteor login tokens. It does not delete OAuth access or refresh tokens" — OAuth bearer auth "accepts any unexpired token... without checking whether the user is active," and refresh handling "does not check the user's active state before issuing a new access token." Matches the skill's claim almost verbatim. Fix versions (8.5.0/8.4.2/8.3.4/8.2.4/8.1.5/8.0.6/7.13.8/7.10.12) match exactly. One hair-splitting nuance: the GHSA page itself lists "No CWEs," while CWE-613 (which the skill cites) is attached to the CVE/MITRE record instead — correct for the CVE, just not literally present on the GHSA page. `nvd.nist.gov`, `osv.dev`, and several other trackers were unreachable from this sandbox; version/CWE corroboration beyond the GHSA page itself rests on convergent WebSearch snippets (OSV, SentinelOne, Mend, PT Security), not direct re-fetches.
- **OpenClaw CVE-2026-53830 (GHSA-275c-xpvc-jgfw)** — REAL-AND-MATCHES. Verified directly on GitHub's own advisory page (`github.com/advisories/GHSA-275c-xpvc-jgfw`, loaded fine). Title "Slack and Zalo webhook secrets could remain active after secrets.reload," affected ≤2026.4.21, fixed 2026.4.22, CWE-613 confirmed directly on the page. Advisory text: "a caller with an old webhook secret during the stale-secret window could keep [being] accepted," which "could deliver webhook events briefly after the operator expected revocation" — matches the skill's "secret store got a new value but the verification path didn't require it" framing. One flagged paraphrase, not an error: the advisory never says "signature verification" by name — the skill's "the webhook-signature-verification path kept accepting requests signed with the old secret" is a reasonable technical inference (Slack/Zalo webhook secrets are standardly used for HMAC checks) rather than a verbatim detail from the source. Not wrong, slightly more specific than documented.

No change needed to `skills/disconnect-guard/SKILL.md`. `python tools/validate.py` → `OK: 57 skills valid and consistent with README.` (unchanged — this round touched no skill files, only `BACKLOG.md`).

Follow-up for the next run: with `disconnect-guard` checked off the due-dates list, `lockscreen-guard` (2026-11-24) ~2026-12-08 is next and already 1 day overdue — pick that one next rather than treating today's catch-up as having cleared it too. After that: `elevate-guard` (2026-11-25) ~2026-12-09 (due today), `digest-guard` (2026-11-26) ~2026-12-10, `email-guard` (2026-11-27) ~2026-12-11, `revoke-guard` (2026-11-16, re-audited 2026-11-30) ~2026-12-14, `subscription-guard` (2026-11-17, re-audited 2026-12-01) ~2026-12-15, `recycle-guard` (2026-11-18, re-audited 2026-12-02) ~2026-12-16, `mention-guard` (2026-11-20, re-audited 2026-12-04) ~2026-12-18, `payout-guard` (2026-11-21, re-audited 2026-12-07) ~2026-12-21. No unchecked new-skill candidates remain. Worth flagging again, since it recurred: 2026-12-08 appears to have been skipped entirely, same pattern the 2026-12-07 round flagged for 2026-12-05/06 — if this keeps recurring, the scheduled-task configuration itself is worth checking rather than just continuing to absorb the backlog into later catch-up rounds.

## Drift-audit: `payout-guard` fact-check, 2 days overdue (due ~2026-12-05, no run on 2026-12-05/06) — found and fixed a real citation drift (2026-12-07)

Git hygiene first: `git status`/`git log --oneline -10` showed local `main` already matching `origin/main` at `057490d` (2026-12-04's `mention-guard` fix) with a clean working tree — `git fetch origin main` confirmed no divergence either direction, so no stale-ref issue this round. Note for whoever reviews run history: there appear to be no commits dated 2026-12-05 or 2026-12-06 — this daily routine looks like it didn't run (or produced nothing) those two days, so `payout-guard`'s drift-audit (due ~2026-12-05 per 2026-12-04's own follow-up note) is picked up 2 days late rather than on schedule. `python tools/validate.py` passed (`OK: 57 skills valid and consistent with README.`) before this round.

Confirmed zero unchecked items anywhere in this file (`grep -n '^- \[ \]' BACKLOG.md` → no matches). Per the due-dates queue left by 2026-12-04's round, the earliest-due audit was `payout-guard` (shipped 2026-11-21) ~2026-12-05, with `disconnect-guard` (2026-11-22) ~2026-12-06 also now overdue; picked `payout-guard` as the more-overdue of the two.

Delegated independent re-verification of `payout-guard`'s two grounding citations to a subagent (kept the WebSearch output out of context), instructed to check primary sources over secondary summaries. **One held up clean; the other had a real, if narrow, drift** — same pattern as the 2026-12-04 and 2026-12-02 rounds, a reminder not to assume "shipped with citations already re-verified once" means permanently settled:

- **FBI IC3 PSA I-091019-PSA** ("Business Email Compromise: The $26 Billion Scam," Sept 2019) — REAL-AND-MATCHES on the complaint count and loss figure: 1,053 complaints of the payroll-diversion/direct-deposit-change pattern, Jan 2018–June 2019, $8,323,354 (~$8.3M) in reported losses — both numbers correctly attributed to this specific BEC sub-type, not the PSA's broader $26B headline figure. **Drift found:** the PSA's own wording is "the **dollar loss** of direct deposit change requests increased more than **815 percent**" in that window — the skill's "direct-deposit change requests up over 800%" reads as a request-*volume* increase, but the PSA's 815% figure describes the *loss-dollar amount*, not the count of requests. Directionally not wrong (815% > "over 800%"), but it mislabeled which metric grew — the same kind of single-sentence mechanism-mislabeling the 2026-12-04 (`mention-guard`) and 2026-12-02 (`recycle-guard`) rounds each found. `ic3.gov` was unreachable from this sandbox; rests on WebSearch-indexed excerpts of the PSA's own text plus a corroborating Proofpoint write-up citing the same figures, not a direct fetch.
- **Microsoft "Storm-2657" / "Payroll Pirate" campaign** (Oct 2025, Workday direct-deposit hijacking via AiTM-phished SSO, concealed via an inbox rule) — REAL-AND-MATCHES on the core mechanism, corroborated via Microsoft's own blog (microsoft.com/en-us/security/blog, Oct 9 2025) plus The Register, BleepingComputer, and The Hacker News. **Minor nuance, not a hard drift:** Microsoft describes *two* separate initial-access paths — some compromised accounts simply had no MFA enrolled, others had MFA but it was defeated in real time by the AiTM proxy — and the skill's original phrasing ("AiTM, no MFA step-up required on the target account") collapsed both into one description, reading as if every case lacked MFA entirely. Fixed for precision alongside the main drift since it was a one-clause touch-up to the same sentence, not because it was materially wrong (the skill's underlying point — no step-up protection on the sensitive Workday action itself — holds either way).

Fixed both in `skills/payout-guard/SKILL.md`'s grounding paragraph (line 10, the only place in the skill touching these citations — checked via `grep -n "800%\|815%\|1,053\|8\.3M\|no MFA" skills/payout-guard/SKILL.md examples/payout-guard.md README.md examples/README.md`, no other file restates the figures): "direct-deposit change requests up over 800% in that window" → "during which the PSA reports the *dollar loss* from direct-deposit change requests rose more than 815%"; and "(AiTM, no MFA step-up required on the target account)" → "via adversary-in-the-middle (some targeted accounts had no MFA at all, others had MFA that the AiTM proxy intercepted in real time)". `python tools/validate.py` → `OK: 57 skills valid and consistent with README.` (skill count unchanged — citation correction, not a new or removed skill).

Follow-up for the next run: with `payout-guard` checked off the due-dates list, `disconnect-guard` (2026-11-22) ~2026-12-06 is next and already 1 day overdue — pick that one tomorrow rather than treating today's catch-up as having cleared it too. After that: `lockscreen-guard` (2026-11-24) ~2026-12-08, `elevate-guard` (2026-11-25) ~2026-12-09, `digest-guard` (2026-11-26) ~2026-12-10, `email-guard` (2026-11-27) ~2026-12-11, `revoke-guard` (2026-11-16, re-audited 2026-11-30) ~2026-12-14, `subscription-guard` (2026-11-17, re-audited 2026-12-01) ~2026-12-15, `recycle-guard` (2026-11-18, re-audited 2026-12-02) ~2026-12-16, `mention-guard` (2026-11-20, re-audited 2026-12-04) ~2026-12-18. No unchecked new-skill candidates remain. Worth flagging for whoever next reviews run cadence: two routine days (2026-12-05, 2026-12-06) appear to have been skipped entirely — if this recurs, the scheduled-task configuration itself may be worth checking rather than just continuing to absorb the backlog into later catch-up rounds.

## Drift-audit: `mention-guard` fact-check, due on schedule — found and fixed a real citation drift (2026-12-04)

Git hygiene first: clone's `HEAD` was detached 2 commits ahead of the local `main` branch ref —
at `0dacd3a` (2026-12-02's `recycle-guard` fix) with `78b9d58` (2026-12-01's `subscription-guard`
grounding commit) in between — while local `main` was stale at `3847adc`. `git log --oneline
HEAD..origin/main` confirmed `origin/main` had nothing local `HEAD` lacked, so this was a clean
fast-forward with nothing unpushed; fixed with `git checkout main && git merge --ff-only 0dacd3a
&& git push origin main` (both prior days' commits had in fact already reached `origin/main`
before this round — the push reported "Everything up-to-date" — so only the local `main` ref
itself needed advancing). `python tools/validate.py` passed (`OK: 57 skills valid and consistent
with README.`) before this round.

Confirmed zero unchecked items anywhere in this file (`grep -n '^- \[ \]' BACKLOG.md` → no
matches) and that `mention-guard` (shipped 2026-11-20) was the next drift-audit due per
2026-12-02's own follow-up note — due ~2026-12-04, today, exactly on schedule.

Delegated independent re-verification of `mention-guard`'s four grounding citations (Confluence
CVE-2017-9505, Flarum CVE-2023-22488, Mattermost CVE-2023-2792, Mattermost CVE-2026-1629 /
MMSA-2026-00580) to a subagent, kept its WebSearch/WebFetch output out of context, instructed to
check primary sources and the exact mechanism match, not just whether each CVE exists. **Three
held up clean; the fourth had a real, if narrow, drift** — independently re-ran that one via my
own WebSearch before editing anything, same practice as 2026-12-02's round:

- **Confluence CVE-2017-9505** — REAL-AND-MATCHES. Atlassian's own tracker (CONFSERVER-52560): a
  user who started watching a page while they had access kept receiving workbox notifications for
  new comments after that access was revoked, because the notification path never re-checked.
  `jira.atlassian.com` was unreachable from this sandbox; rests on a search snippet of the primary
  ticket plus an independent Tenable mirror, not a direct page fetch.
- **Flarum CVE-2023-22488** (GHSA-8gcg-vwmw-rxj4) — REAL-AND-MATCHES, verified directly on
  GitHub's advisory page. The skill's quoted sentence is a **verbatim** quote from the advisory,
  not a paraphrase. Affected <1.6.3, fixed 1.6.3, CWE-862.
- **Mattermost CVE-2023-2792** — REAL-AND-MATCHES. NVD's own title for the CVE is literally
  "Ephemeral messages return private channel contents in permalink previews" — a direct match for
  the skill's framing. MMSA-2023-00161, affected 7.1.0–7.1.9, fixed 7.1.10/7.8.5/7.9.4/7.10.1+.
- **Mattermost CVE-2026-1629 (MMSA-2026-00580)** — **REAL-BUT-DRIFTED.** CVE ID, product, and
  affected range (10.11.0–10.11.10, fixed 11.4.0/10.11.11+) all check out via NVD/convergent
  trackers. But the skill said the stale preview served "until the cache expired or was reset,"
  implying a TTL — no source found describes any time-based expiry for this bug. The actual two
  exit conditions, per the PT Security database (independently confirmed via my own WebSearch,
  not just the subagent's): the cache being reset, **or the viewer logging in again**. There is no
  TTL involved at all. This mattered beyond the one sentence: Step 3's audit question used this
  citation to argue "the Mattermost advisory's fix was explicit cache invalidation, not a shorter
  TTL" — an implementation-mechanism detail no fetched source actually supports (we only confirmed
  fixed *versions*, not the fix's mechanism). `nvd.nist.gov` and `dbugs.ptsecurity.com` both failed
  to resolve from this sandbox on both the subagent's and my own independent attempts, so this
  rests on convergent WebSearch snippets of those pages, not a direct fetch.

Fixed both spots in `skills/mention-guard/SKILL.md`: the grounding paragraph's "until the cache
expired or was reset" → "until the cache was reset or the viewer logged in again" (line 10), and
Step 3's parenthetical, which no longer attributes an unverified fix-mechanism detail to "the
Mattermost advisory" and instead states the general audit logic on its own terms — invalidating
the cache entry on access revocation closes the window outright, a shorter TTL only narrows it
(line 35). Checked `examples/mention-guard.md` (`grep -n "CVE-2026-1629\|cache expired\|TTL"`) —
it references the CVE only by shape ("a cached preview outliving the viewer's access"), doesn't
restate the "expired or was reset" wording, so needed no change. Checked `README.md` and
`examples/README.md` for duplicated figures — both only link to the skill/example file. `python
tools/validate.py` → `OK: 57 skills valid and consistent with README.` (skill count unchanged —
citation correction, not a new or removed skill).

Follow-up for the next run: with `mention-guard` checked off the due-dates list, the next
drift-audit due is `payout-guard` (2026-11-21) ~2026-12-05 — due tomorrow. After that:
`disconnect-guard` (2026-11-22) ~2026-12-06, `lockscreen-guard` (2026-11-24) ~2026-12-08,
`elevate-guard` (2026-11-25) ~2026-12-09, `digest-guard` (2026-11-26) ~2026-12-10, `email-guard`
(2026-11-27) ~2026-12-11, `revoke-guard` (2026-11-16, re-audited 2026-11-30) ~2026-12-14,
`subscription-guard` (2026-11-17, re-audited 2026-12-01) ~2026-12-15, `recycle-guard` (2026-11-18,
re-audited 2026-12-02) ~2026-12-16. No unchecked new-skill candidates remain — if no audit turns
out due tomorrow, the next round should run a fresh novelty/research pass rather than force a pick
or invent busywork. Worth flagging for whoever picks up a future `mention-guard` re-audit: this
round's Step 3 edit kept the TTL-vs-invalidation *teaching point* (still generally true of caches)
but stopped grounding it in an unverified claim about this specific advisory's fix mechanism —
don't re-attribute that mechanism detail back to the CVE without a primary source that actually
states it.

## Drift-audit: `recycle-guard` fact-check, due on schedule — found and fixed a real citation drift (2026-12-02)

Git hygiene first: clone's `HEAD` was detached one commit ahead of the local `main` branch ref,
at `78b9d58` (yesterday's `subscription-guard` drift-audit commit) — `git fetch origin main`
confirmed `origin/main` was already at `78b9d58` too, so the commit had pushed fine; only the
local `main` ref hadn't been fast-forwarded (the same recurring lag prior rounds hit). Fixed with
`git checkout main && git merge --ff-only 78b9d58` (clean fast-forward, no conflict, nothing to
push for that step alone). `python tools/validate.py` passed (`OK: 57 skills valid and consistent
with README.`) before this round.

Confirmed zero unchecked items anywhere in this file (`grep -n '^- \[ \]' BACKLOG.md` → no
matches) and that `recycle-guard` (shipped 2026-11-18) was the next drift-audit due per
yesterday's own follow-up note — due ~2026-12-02, today, exactly on schedule.

Delegated independent re-verification of `recycle-guard`'s single grounding citation (Lee &
Narayanan's Princeton number-recycling study) to a subagent, kept its WebSearch/WebFetch output
out of context, instructed to check primary sources rather than take the skill's existing wording
on faith. **Unlike the last several rounds, this one found a real drift, not a clean bill of
health** — then independently re-ran the two flagged points myself via WebSearch before writing
anything, since a subagent's own correction deserves the same skepticism as the original claim:

- The paper exists exactly as cited — Kevin Lee and Arvind Narayanan (Princeton CITP), eCrime
  2021 (full title adds "...at Mobile Carriers in the United States," immaterial trim) — confirmed
  via the Princeton CITP blog post, the authors' own study site (`recyclednumbers.cs.princeton.edu`),
  and Krebs on Security's coverage.
- **Drift #1 (sample-size framing):** the skill's "259 recycled numbers... 83% found vulnerable"
  made it read as if all 259 were confirmed recycled. Actually 259 is the *sample* of numbers
  available to new subscribers that were tested; 215 of those 259 (83%) were confirmed both
  recycled *and* vulnerable — the 83% figure itself was right, but the premise it was computed
  from wasn't stated. The "100 of 259 tied to breach credentials" figure was independently
  confirmed accurate as originally worded, no change needed there.
- **Drift #2 (misattributed mechanism):** the skill said "carrier-provided reverse number-lookup
  tools" had no rate limit, implying the carriers themselves offered a previous-owner lookup
  service. Independently confirmed via the Princeton CITP blog, Krebs on Security, and the
  authors' own eCrime slides: the "no rate limit" finding is about T-Mobile's and Verizon's
  *prepaid number-selection/number-change* interfaces (unlimited queries, letting an attacker
  cycle through available numbers), a completely different mechanism from the PII reverse-lookup
  step — which the paper ran through two named **third-party** people-search services,
  **BeenVerified and Intelius**, not any carrier tool. The skill's wording had conflated two
  distinct findings from the same paper into one sentence that attributed the wrong capability to
  the wrong party.

Rewrote `skills/recycle-guard/SKILL.md`'s grounding paragraph (the only text in the skill that
touches this citation — checked via `grep -n "259\|BeenVerified\|Intelius\|rate limit"
skills/recycle-guard/SKILL.md`) to state the 259/215 sample framing correctly and to correctly
attribute the rate-limit finding to the carriers' own number-selection/change interfaces and the
reverse-PII-lookup step to BeenVerified/Intelius specifically. The skill's actual audit
methodology (Steps 1–3, Report, Boundaries) made no claim that depended on either inaccuracy, so
only the grounding paragraph changed — the mechanic the skill audits (an app never re-verifying
phone ownership after enrollment) is unaffected by the correction. `python tools/validate.py` →
`OK: 57 skills valid and consistent with README.` (skill count unchanged — this was a citation
correction, not a new or removed skill). Also checked `README.md` and `examples/README.md` for
any duplicated figures from this citation (`grep -rn "recycle-guard"` outside the skill's own
file) — both only link to the skill/example file, neither restates the numbers, so no other file
needed changes.

Follow-up for the next run: with `recycle-guard` checked off the due-dates list, the next
drift-audit due is `mention-guard` (2026-11-20) ~2026-12-04 — 2 days out, too soon for tomorrow.
After that: `payout-guard` (2026-11-21) ~2026-12-05, `disconnect-guard` (2026-11-22) ~2026-12-06,
`lockscreen-guard` (2026-11-24) ~2026-12-08, `elevate-guard` (2026-11-25) ~2026-12-09,
`digest-guard` (2026-11-26) ~2026-12-10, `email-guard` (2026-11-27) ~2026-12-11, `revoke-guard`
(2026-11-16, re-audited 2026-11-30) ~2026-12-14, `subscription-guard` (2026-11-17, re-audited
2026-12-01) ~2026-12-15. No unchecked new-skill candidates remain — if no audit turns out due
tomorrow (2026-12-03), the next round should run a fresh novelty/research pass rather than force a
pick or invent busywork. Worth noting for calibration: this round is a reminder that "nothing
drifted" shouldn't be assumed by default just because the last several rounds found nothing — this
citation had been sitting with a real, if subtle, misattribution since the skill shipped
2026-11-18, caught only because this round's re-verification checked the specific mechanism, not
just whether the cited paper exists and is in the right ballpark.

## Drift-audit: `subscription-guard` fact-check, due on schedule (2026-12-01)

Git hygiene check first: `git fetch origin main` confirmed local `main` already matched
`origin/main` at `3847adc` (yesterday's `revoke-guard` drift-audit commit) with a clean working
tree — no detached-HEAD/stale-ref issue this round, unlike the last several. `python
tools/validate.py` passed (`OK: 57 skills valid and consistent with README.`) before this round.

Confirmed zero unchecked items anywhere in this file (`grep -n '^- \[ \]' BACKLOG.md` → no
matches) and that `subscription-guard` (shipped 2026-11-17) was the next drift-audit due per
yesterday's own follow-up note — due ~2026-12-01, today, exactly on schedule. Per that note,
skipped re-verifying the GitLab HackerOne #3049150 citation added 2026-11-28 (already
independently confirmed against the primary source that day) and spent the round's budget on the
three CVE citations instead.

Delegated independent re-verification to a subagent (kept the WebSearch/WebFetch output out of
context), instructed to check primary sources (NVD/GHSA/vendor advisories) over secondary
summaries. **All three held up — nothing in the skill text needs correction:**

- **Strawberry GraphQL CVE-2026-35523** (GHSA-vpwc-v33q-mq89) — REAL-AND-MATCHES. Confirmed by
  fetching the GitHub Security Advisory page directly: the legacy `graphql-ws` subprotocol handler
  (Strawberry ≤0.312.2, fixed 0.312.3) doesn't require a `connection_init` handshake to complete
  before processing subscription `start` messages, so a client can skip it and have the
  subscription run with the `on_ws_connect` auth hook never invoked — the advisory's own wording
  matches the skill's almost verbatim, including the hook name. `graphql-transport-ws` is
  unaffected (it gates on `connection_acknowledged`). CVSS 7.5, CWE-306.
- **Parse Server CVE-2026-32594** (GHSA-p2x3-8689-cwpg) — REAL-AND-MATCHES. Confirmed by fetching
  the advisory page directly: "The GraphQL WebSocket endpoint for subscriptions does not pass
  requests through the Express middleware chain," bypassing auth, forced-introspection limits, and
  complexity limits. Fix was removing the feature entirely (the `createSubscriptions` method and
  the `subscriptions-transport-ws` dependency both dropped), matching the skill's claim precisely.
  Fixed in 8.6.40 / 9.6.0-alpha.14.
- **Neo4j GraphQL CVE-2026-5423** (GHSA-fcpg-3fw5-vc65) — REAL-AND-MATCHES, with a sourcing
  caveat worth recording: the GHSA page itself, NVD, OSV, Snyk, and neo4j.com were all
  unreachable from this session's sandboxed network, so this rests on convergent secondary
  aggregators (Mend.io, Rapid7, Feedly, INCIBE, Lutra Security) rather than a direct primary-page
  read — a weaker evidentiary footing than the other two this round, worth a future round
  retrying the primary GHSA page directly if network access improves. Those sources independently
  agree: `@neo4j/graphql` <7.5.6 (and <5.12.14) fails to verify the authenticity of a
  client-supplied, pre-decoded JWT passed via subscription `connectionParams`, letting an
  unauthenticated client forge claims that are then trusted for subscription authorization — CWE-302,
  CVSS 8.2 (v4.0), matching the skill's "JWT ... without verifying its signature" framing as a fair
  paraphrase.

No change needed to `skills/subscription-guard/SKILL.md`. `python tools/validate.py` →
`OK: 57 skills valid and consistent with README.` (unchanged — this round touched no skill files,
only `BACKLOG.md`).

Follow-up for the next run: with `subscription-guard` checked off the due-dates list, the next
drift-audit due is `recycle-guard` (2026-11-18) ~2026-12-02 — due tomorrow. After that:
`mention-guard` (2026-11-20) ~2026-12-04, `payout-guard` (2026-11-21) ~2026-12-05,
`disconnect-guard` (2026-11-22) ~2026-12-06, `lockscreen-guard` (2026-11-24) ~2026-12-08,
`elevate-guard` (2026-11-25) ~2026-12-09, `digest-guard` (2026-11-26) ~2026-12-10, `email-guard`
(2026-11-27) ~2026-12-11, `revoke-guard` (2026-11-16, re-audited 2026-11-30) ~2026-12-14. No
unchecked new-skill candidates remain — if `recycle-guard`'s audit turns out too soon to run
tomorrow, the next round should do a fresh novelty/research pass rather than invent busywork.

