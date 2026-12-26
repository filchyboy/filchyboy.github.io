---
layout: post
title: "Daily Dev Log - 2026-12-25"
date: 2026-12-25
categories: [daily, build-in-public]
tags: [dev-tracker]
---

<!-- SECTION: DAILY-PLAN START -->
<!-- publication-digest: df7b4ad85d0103543e2e0de4eee88b7b4fa19e8aae95126b883fe0719f7bbfb6 -->
<!-- publication-revision: a3145cbf0a484235946e95ffd2666960 -->
<!-- plan-generated: 2026-12-25T13:40:29.953032+00:00 -->

## Today's plan

Yesterday’s plan separated release preparation from the missing Appointment owner journey. Since then, the release console gained a tested path for starting guarded actions, support gained broader database contention proof, and local browser tools gained appointment changes and commerce proposals. Those are useful advances, but the reviewed Appointment receipt and consented buyer proof remain absent from the current source-owned records. I would keep the first action with Appointment Operations: identify the serving release and admitted owner window, then obtain the ordinary email and free-booking observations that can move the wedge forward.

### Main Focus

First, ask the release owner which application, assets, workers and owner pair are admitted for the next observation window. Scheduler and Redis handoff work now has broader offline coverage, including later cadence checks that repair earlier missed publication slots. The source still keeps live transition on hold. Use that evidence to review the intended release and recovery conditions, rather than treating a successful isolated rehearsal or the new console as permission to replace the running service. (`asie-staging-admission-and-fixture`)

Within the admitted window, have the ordinary owner save and test transactional email, then follow a free booking through creation and its confirmation. Record the booking result separately from whether its message was accepted, delivered, held or still unknown. The earlier email-settings deployment remains useful preparation; the tracker still lacks the completed booking and delivery cycle. Local appointment change tools now have their own tests, but they cannot supply an observation of this ordinary owner and guest journey. (`asie-booking-payment-confirmation`)

Use the same two owners to check their own booking links, a refused unrelated-account attempt and a successful own-account read afterward. Carry lifecycle, recovery, replay and cleanup into the receipt review. Appointment Operations should accept that integrated evidence before it becomes the basis for a buyer session. The existing local isolation tests and earlier form-definition probe help prepare the check, but neither silently closes the staged booking-link result. (`asie-two-account-isolation`, `asie-reviewed-receipt-closeout`)

### Secondary Work

For secondary work, review the support journey from intake through an approved response, resolution and requester follow-up. The newer MySQL work now covers the specific adoption, intake, reply and metrics races that yesterday’s plan still described as deferred. Keep those results, service-clock behavior and the later lifecycle corrections together when choosing the next release check. Canary observation and known broader test failures remain separate limits; a tested response-time definition is not evidence that customers are receiving faster support.

Keep internal prospect qualification and the draft offer moving only within their existing scope. All seven prospect items remain planned, and the reviewed Appointment receipt still precedes external workflow and buyer-value claims. The new local browser channels can help clarify which actions are reads, proposals or human-approved changes, but their setup and archived local proof do not establish a consenting participant or willingness to pay. After receipt acceptance, Founder Operations can qualify the participant and observe the workflow and operating burden. (`appointment-qualified-prospect-proof-01`, `appointment-qualified-prospect-proof-02`)

### Maintenance

For maintenance, validate the newly reachable owner spend controls and the links from checkout to existing order history in the intended release. Keep the catalog import recovery test in its actual scope: a mounted interface with a simulated server, while the integrated database, worker and browser journey remains open. Yesterday’s ten Billing static-analysis findings now have a focused repair and polling tests, so carry forward their new evidence rather than repeating the old blocker. Shared transport and clean-install fixes also need to retain their focused scope when combined with other changes.

### Parked

Keep installed protected-release activation, broad launch and completed buyer proof parked. The release console now has a tested browser journey for starting actions, and the scheduler has stronger offline receipts, but live release, the physical key and native dialog remain outside that console proof. Commerce proposals still require the person to submit the ordinary form. Independent support, commerce and platform progress should remain visible without being mistaken for the missing Appointment acceptance receipt.

<!-- plan-unit-ids: selection-5255b91bd9e1525bc5495367240592d363fd3eefbd95ca5690a90d6986619778 -->
<!-- SECTION: DAILY-PLAN END -->


<!-- SECTION: ACCOMPLISHED START -->
<!-- publication-digest: 988bf358efdab7b52c757205e1c6f1b8fb883b9bf3a25e95f1c9bea613e57f23 -->
<!-- publication-revision: 5995382a782044a0ae6d2b0510b23d17 -->
<!-- accomplished-generated: 2026-12-26T13:53:40.770343+00:00 -->

## Update for 2026-12-25

Evidence captured on 2026-12-26 for this retrospective.

### Scope and evidence

The December 25 Pacific-time inventory contains 76 merged pull requests and one closed without merge across the two repositories checked. Seventy-four merges belong to the application repository and two to orchestration. Fifty-three went into develop, eight into the staging branch, two into main and thirteen into intermediate branches. Backports and intermediate checkpoints often represent the same work, so these are activity counts rather than 76 shipped features. This account was reconstructed on December 26 from the completed day’s records.

### Appointment email and owner proof

Appointment email gained two practical source changes: an owner can choose their own mail server, and booking guests can receive the transactional messages used for verification and lifecycle changes. The owner page, delivery code and focused tests advanced, followed by staging backports. The mail-server driver records server acceptance and preserves uncertainty after a lost answer; it does not provide mailbox-delivery or reading evidence. Local transport tests and a buildable promotion are progress toward the owner cycle, not proof that the owner configured it or a guest completed a booking.

Temporary test owners gained an environment-scoped configuration switch and a staging backport so the next appropriate configuration release can retain that lane. Admission, authentication, expiry and cleanup remain separate obligations. The source explicitly says merging changes nothing on the running service. The ordinary CLI staging-release path was also repaired after it had incorrectly depended on unfinished protected-installation controls. That restores the existing separation; protected-installation qualification is not a new gate for an ordinary authorized staging release.

A recorded owner decision accepted W07 only as bounded local provider-cancelled appointment-hold evidence. The signed synthetic HTTP cohort contains seven tests and 97 assertions; the separate disposable MySQL workflow suite contains 48 tests and 2,329 assertions, including its named lock-wait cases. The winning MySQL states were injected under the lock, so this does not establish a simultaneous end-to-end provider, Calendar and Commerce race. Installed handling, real settlement and recovery remain outside that acceptance. Full A02 and the owner handoff remain blocked or planned. (`agc-00-contracts`, `edp-appointment-owner-handoff`)

### Model and operator workflows

Chat moved onto a shared model gateway that joins model selection, usage records, spend reservation and settlement. Some other product send paths still bypass it, and the plan is not complete. Follow-up scheduler work connected the existing stale-call settlement handler and its admission rule across the development and staging branches. Tests covered bounded recovery and competing spend on disposable databases, with fake provider responses; no real provider call or live financial outcome was established.

Billing operator notices were connected to the transactional address-recipient path, and reconciliation notices were split into smaller owned tasks. Ticket-provider support gained the missing update and close implementations and configuration. Those ticket operations had no current in-application caller, so this repairs a latent path rather than proving an operator used it. Focused tests passed for the changed paths while unrelated reconciliation and configuration failures remained documented; configured addresses and actual delivery still need their own observation.

### Support and identity evidence

Support follow-through repaired account-first routing, privacy-response authority and revision-safe resolution behavior. A later recorded run passed across all 32 CustomerOperations feature files, with five tests skipped, at its named revision, superseding several failures noted in the earlier update. Subsequent work added focused MySQL proof for ordinary resolution persistence, current actor authority and transactional visibility selection. Those later cohorts are bounded evidence; the broader state-machine gate and documented reopening work remain open. They do not establish blanket live-service acceptance.

Identity gained recovery tests for missed callbacks, bounded reconciliation, retry ownership and outbox delivery, plus privacy snapshots for provider action records. The lost-acknowledgement case uses a simulated idempotent receiver, so one effective test delivery is not a live provider guarantee. Evaluation Registry work added same-named account-isolation and receipt ownership proof to an already mounted journey, with staging and rollout deferred. Focused data-integrity fixes also tightened analytical sample admission and the structured evidence required for erasure-ledger exports.

### Release observation and protected work

The orchestration console gained a choice between local CI and staging release, plus a read-only health screen. Local CI exports an exact committed revision into a scratch tree and leaves uncommitted edits out; health reports distinguish a problem from an unread or unchecked source. The recorded Chromium journeys and reported suite passes support those interfaces. The health check did not exercise the actual staging host, and local CI results are not a deployment receipt.

Protected scheduler work added reviewed-source checks, evidence readers and rollback-budget enforcement, then rehearsed client reversal and protected workloads on disposable storage. Recorded checks of installed reader components returned signed refusals rather than positive admission, which is useful evidence of the hold, not activation. Intermediate branches were later joined through source reconciliation; earlier notes saying the forward-port was still open are superseded by its merge. Calibration, connection tests and synthetic workload results remain separate from a live startup or rollback guarantee.

The staging branch received controlled scheduler and support source, with coordinated rollback rules and later repairs to the maintenance source and settlement dependencies. The ordinary release correction and the owner-email backports are distinct parts of that history. A separate procedure change now accepts qualifying rehearsal output within the bounds already signed by the owner, while preserving the existing fallback outside them. Source promotion, offline rollback proof and the removal of a redundant confirmation do not establish that this particular release was built, deployed or accepted.

### Browser and agent qualification

Browser-metadata inspection advanced through several separately bounded attempts, but it still ended in incomplete refusals. The latest retained result has no observation and does not preserve the precise internal limit or traversal state. Its default zero count therefore proves neither full-page absence nor complete inspection, and generic refusal wording does not prove that the user cancelled. Offline decoder qualification and documentary proposals remain different evidence from successful discovery or a production browser channel.

Agent-boundary availability work retained two consecutive complete 150-test runs at the recorded historical source revision, while leaving the cause of earlier intermittent denials unconfirmed. Additional deterministic revocation and startup-monitoring tests clarified bounded enforcement behavior without changing deployed entrypoints. The startup fixture’s 16 passing cases are focused qualification, and later inherited changes are not covered merely because the older combined run passed.

### Validation and maintenance

Test infrastructure reduced repeated migration work through reusable per-process schemas, moved expensive optional model services out of normal test startup and made debugger activation explicit for ordinary targets. A separate guard protects shared application containers from accidental commands in linked worktrees. These are measured or focused harness improvements, not a promise of the same speedup everywhere. Known-pin drift skips in retained-copy tests remain skips, and the Python baseline successor still withholds collection and approval despite completed prerequisite observations.

The frontend follow-up reported a full pass of all 2,200 active suites and 19,226 tests after query-context and audit-workflow repairs, with two suites and 23 tests still skipped. Mapping tests were isolated from real configuration, WooCommerce event and validation rules were repaired, and the admin template limit began honoring its request. The WooCommerce mapper still has no identified production caller in this repository. Structured logging gained its first bounded conversion wave, and dead-letter consolidation gained a plan rather than a completed implementation.

Dependency and preview-runtime updates were paired with focused compatibility checks, while dashboard provisioning and the local logging stack gained concrete startup and display evidence. Dashboards shown with simulated metrics are different from observing real application telemetry. Compatibility deferrals, incomplete checks and unrelated failures remain in the source records, so this is not a clean security or production-readiness certificate. The Appointment integrated receipt and consented buyer proof remain outstanding after all of this activity. (`asie-reviewed-receipt-closeout`, `appointment-qualified-prospect-proof-02`)

<!-- accomplished-unit-ids: selection-e41af9e7737ab23ff468ee53d0d28768b9f7a5a828a0e8476f476d7fe13e8ceb -->
<!-- SECTION: ACCOMPLISHED END -->
