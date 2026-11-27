# Platform

## Source map

- [Private hosted Stride Site](https://stride-bpa-study-kabilen.kabilenmukundhan.chatgpt.site). Owner-only Site audience and application approval were verified; do not infer public access from older handoffs. `?guest=1#practice` remains the memory-only development fixture path and does not bypass hosted access.
- Use the private repository linked in the [project brief](../BRIEF.md#code-repository). Start with its README, `dist/wsap-events.js`, `docs/wsap-research.md`, `dist/presentation-coach.js`, and `worker/auth.mjs`. Use the existing Site configuration when publishing.

## Working constraints

- Keep guest attempts, notes and rehearsals in memory. Account roles currently distinguish student and advisor signup. Advisor signup does not grant access to student records.
- Question practice belongs to objective components. Keep Banking and Finance questions within that event. Use official judging criteria only where verified, and distinguish general self-review from official scoring. Middle Level and state supplements are outside the verified national catalog.
- The rules coach uses deterministic measurements; an optional browser-local model can generate skill quizzes and event-specific critique on compatible desktop hardware. Keep audio temporary, transcription opt-in and local where supported, and content assessment with a human reviewer. Any external AI API needs owner approval, including free APIs.
- Event coverage, year/level filtering and generated content should be labeled according to implementation and evidence. Keep authorized past papers separate from original practice.

## November 14 draft checkpoint

- [PR #1](https://github.com/Kabi5647/BPA/pull/1) contains event plans, 32 original Banking and Finance questions, practice levels, isolated Next/Three introduction and six-character recovery. See the draft's development checkpoint for architecture, tests, asset comparisons and remaining gates.
- Preserve approved accounts, account-scoped progress and server-side Premium gates. A recovery code cannot grant approval or entitlement; only its salted verifier is stored. Codes expire after 30 days, permit five failed guesses and are consumed atomically.
- Real-phone performance and hosted migration remain separate from passing local code tests. No production release of this draft has been made.

## November 15 event-learning checkpoint

- Draft PR #1 head `8a267b5fd2e9c574976acca0d339d4ae28fba714` has 94 event records, 660 official competencies and 46 presentation rubric contexts. Read `docs/curriculum-sources.md`, `docs/practice-content.md`, `docs/learning.md` and `docs/presentation-ai.md` before expanding this implementation.
- Practice packs are generated from readable source and loaded one event at a time. Do not commit the raw PDF, generated full bank, runtime databases or keys. Original questions require independent review. Static lexical candidate alignment leaves 207 explicit skill gaps; never silently fill these with another event or generic questions.
- Completed event history uses immutable account-scoped endpoints and migration 0003. Profile snapshots retain active attempts; do not reintroduce completed-history truncation. Preserve idempotent retry, cursor pagination, identity checks and complete exports.
- The browser reported that its local model cannot run on this hardware. The owner requested preparation of a cloud option only. The documented Cloudflare proposal is synthetic-only initially with $0 additional spend and is not enabled. Verify account/billing/binding support and obtain explicit external-inference approval before any call; student use requires further notices/permissions review.
- Full local build and 78 tests passed, plus legacy regressions; exported source hashes were verified. Current production remains owner-only version 8 without the draft's migrations/features. See the November 15 handoff for remaining release gates.

## November 16 teaching and private-landing checkpoint

- Current draft head `2d4a70fa17a01453a683826d14b238330579badc` provides 274 event lesson placements from 50 teaching modules, each ending with five comprehension items. Read `docs/lessons.md` and `docs/development-2026-11-16.md`; original foundations are shared across related events and do not constitute full instruction for all 660 competencies.
- Practice now has 4,622 event-scoped records, including lesson checks. Static candidate alignment is 480 skills with 180 explicit gaps. Preserve original seed IDs and unreviewed labels. Lesson retakes use stable IDs and immutable archived task identity; avoid changing canonical history serialization without compatibility handling.
- Presentation reports derive evidence-grounded rehearsal plans instead of trusting raw model summaries. Keep human-only review and exact quotations. Saved source-link subsets remain compatible, while unrelated pages and criterion changes reject.
- Explicit `#landing` and View landing page links are authenticated. Retain Sites owner-only sharing plus app approval. Production v8's original source has an authenticated landing fallback, so the permalink can be used after sign-in; the new visible link remains in the draft.
- Full integrated check passed 97 tests and all regressions; all 92 sanitized source hashes were checked. No cloud calls, dependencies, Site deployment, migrations or access expansion occurred.

## November 26 integrated private release

- Version 9 uses Sites source commit `607521d2f21d392e2157d992bfb95eaabe3b2e02`; deployment `appgdep_6b08e3f4c2788191973f1bf20940d4da` succeeded. GitHub runtime source `8774c1d671f84e7f94459b9e55415431c88c3d4f` passed 208 tests and 217 reference checks; PR #2 supersedes the older candidate for review. Do not assume draft PR #1 was merged.
- Read `docs/audits/release-acceptance-2026-11-26.md`, `docs/audits/final-independent-audit-2026-11-26.md`, `docs/official-tests-coverage.md`, `docs/presentation-uploads.md` and `docs/presentation-workspace.md` before continuation. Distinguish actual UI, Worker/SQLite tests and simulated R2.
- New modules use canonical event IDs and generated client/Worker validators. Additive migration 0004 stores upload metadata; R2 binding BUCKET stores immutable private originals. Access expiry is enforced; physical cleanup is opportunistic and not scheduled. PDF/PPTX extraction is bounded and separate from AI, audio/video are manual review only.
- Presentation permissions fail closed for prohibited/unresolved events. Advisory rules feedback distinguishes source criteria, evidence, missing evidence and optional activities; no calibrated score, model training, expert review or external inference is claimed.
- Answer selections flush immediately. Snapshot revisions and account epochs prevent old failed requests from rolling back newer answers. Sign-out waits for dispatched writes. Browser unload warning is requested but browser-controlled; wait for Account saved. Invalid event practice/task/lesson routes must return before any load/render retry loop.
- Official sources remain metadata-only: 756 records, 383 mapped; zero permitted interactive conversions. Preserve provider-controlled links and manual notes. Do not expose/import keys without rights and verification.
- Hosted audience, migrations and unchanged owner entitlement were checked independently. Owner application sign-in/password change and actual hosted R2 round trip remain unverified. Public registration/payment/cloud flags were not enabled.
- Do not begin Agents 11/12 until the prior prompt's completion boundaries are handled or the user changes sequencing. Preserve existing student progress and investigate the reported Agent 10 implementation before replacing UI.

## November 27 connected learning and private examinations

- The user explicitly said "Now do the new prompt", superseding the earlier sequencing hold. Agents 11/12 used isolated branches/worktrees and shared canonical event/competency/result contracts. Preserve this phase rather than starting it over.
- Runtime GitHub `4fbfbf1d6c78e6245a28abbf43000a83a8a0efd5`, report head `16ff69aad6f45cdb1d06da6b1b2a04d04c7bd3eb`, [PR #3](https://github.com/Kabi5647/BPA/pull/3), full CI 46069586760 passed269 tests plus build/TypeScript/regressions/217 reference checks. Local root head b07dcf2; report source/runtime SHAs separately. PR #3 is based on prior integration, not an assertion that earlier drafts were merged.
- Read `docs/audits/connected-learning-acceptance-2026-11-27.md`, `docs/connected-learning.md`, `docs/historical-exams.md`, `docs/connected-learning-integration-2026-11-26.md` and `docs/historical-archive-discovery-2026-11-26.md`. The last report and private `data/historical-discovery.json` retain8,099 file metadata records/58 access errors; source access does not establish redistribution permission.
- Existing account_study_state holds learningPreferences and selected learningPlan.eventCodes. Mastery/recommendations derive existing original results, authorized historical attempts and permitted presentation evidence. No second account/mastery DB. No mastery from lesson completion or missing evidence. Historical detail is limited to500 summaries / 5,000 outcomes with partial notices and readiness withheld when appropriate.
- Account client compaction must retain eventLearning.startChoices. Per-event recommendations use target.practiceDifficulty, not official competitionLevel. Task textarea input stages an account-bound pending draft immediately; root flush/navigation drains it, failed text remains copyable. Keep serialized revisions and late-account guards. Examination clocks refresh after streamed bodies and awaited permissions before accepting late answers.
- Migration0005 adds seven private historical tables without seed content or rewriting existing records. Reviewed JSON import stays disabled until separate owner review; source revocation blocks old snapshots too. Question APIs project one current question and20 submitted review rows, never a public database or simulation keys.
- Version10 deployed successfully from Sites source 3af1db63c17e871e3a343311922188d5192b9ece/deployment appgdep_6b09f4ac8e308191a268a6204f3272d3. Owner-only/zero external, seven new tables, unchanged Super Admin/Lifetime Premium and zero real or synthetic imported rows verified after deployment. Production env revision 2 remains empty. Owner application sign-in/password change and real hosted R2 round trip remain unverified.
- New native report in BPA folder: https://docs.google.com/document/d/1carPumUZ63lpEAkvDmZZYOiA9Xrmu3lJL9-4yG46rzw/edit?usp=drivesdk . Distinguish actual loopback browser journeys from Worker/SQLite/VM tests, simulated R2, live schema and field performance. No full Agent10, OCR, expert calibration, full content coverage or p75 Web Vitals claim.

Final report-only commit `16ff69aad6f45cdb1d06da6b1b2a04d04c7bd3eb` also passed [CI run 46070106547](https://github.com/Kabi5647/BPA/actions/runs/46070106547). Native report content and BPA parent folder were verified after writing.
