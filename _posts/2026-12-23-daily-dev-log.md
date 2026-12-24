---
layout: post
title: "Daily Dev Log - 2026-12-23"
date: 2026-12-23
categories: [daily, build-in-public]
tags: [dev-tracker]
---

<!-- SECTION: DAILY-PLAN START -->
<!-- publication-digest: 390751d6d814bb9c4e42b83cf46f29e9417004c066e5084c4e4cc3c901fa59f6 -->
<!-- publication-revision: dff3511c5d164eb595f5e98bbe26d4a7 -->
<!-- plan-generated: 2026-12-23T13:32:36.977294+00:00 -->

## Today's plan

Yesterday’s plan kept the serving release and owner booking result separate from engineering progress. The new prospect checkpoint makes that distinction concrete: the reviewed Appointment receipt and a consented qualified buyer are both still missing. Local verified-page hold and confirmation work advanced, while support gained fuller staff and customer journeys and release orchestration gained its procedure driver and preparation command. I would keep today’s first action with Appointment Operations: establish the applicable release and owner window, then obtain the ordinary email and booking evidence that the prospect gate actually requires.

### Main Focus

First, reconcile the serving application, assets and workers with the applicable release receipt and admitted fixture. The protected candidate build, its admission and the five-role replacement-and-rollback rehearsal are different evidence: the rehearsal is isolated and does not establish live traffic or installed acceptance. Ask the release owner which current admission and observation window apply before proceeding. That avoids turning a newer candidate or a successful offline rollback into permission to test the ordinary owner journey. (`asie-staging-admission-and-fixture`)

Within that verified window, have the ordinary owner configure and test transactional email, then follow a free booking through creation and confirmation. The refreshed checkpoint still lacks a later staging record for that cycle. Retain booking success, mailbox delivery and manual correction as separate observations, including a held or uncertain message. This connects the owner’s setup to a guest outcome; the new local tool confirmation path and the paid checkout handoff cannot substitute for that observed free journey. (`asie-booking-payment-confirmation`)

Use the same current owner pair for successful own-account booking-link use, a refused cross-account attempt and the owner’s own read afterward. The earlier form-definition probe remains narrower evidence, and the checkpoint says the booking-link probe is drafted rather than run. Carry lifecycle, failure recovery and cleanup into the receipt review. Appointment Operations owns that closeout, so a successful local test or a completed deployment should not silently close the integrated acceptance gate. (`asie-two-account-isolation`, `asie-reviewed-receipt-closeout`)

### Secondary Work

For secondary work, review the local WebMCP boundary in its actual scope. A verified page can hold a slot separately from confirming a free booking; the paid path returns to visible checkout instead of taking payment inside the tool. Keep native, staging and production qualification open. The useful next review is whether that contract and its recovery evidence match the admitted local page, not whether an automated interaction can be counted as customer acceptance.

Keep independent support progress visible by reviewing a whole requester journey. The staff workbench and customer portal now cover creation, replies, assignment and reopening in source, alongside attachment custody and explicit Case/Ticket adoption. Check the current release and the deferred browser and canary evidence before calling that an operating service. A published reply and a published attachment have different visibility, and historical tickets should keep their existing identity until explicitly adopted.

For the prospect plan, limit current work to the internal checkpoint and draft offer until the reviewed Appointment receipt exists. The refresh retains all seven items as planned and still has no qualified participant record. Keep the guide aligned with self-service and staff-review bookings, but do not turn that alignment into a completed qualification or external session. After Appointment Operations accepts the receipt, Founder Operations can qualify a consenting buyer and record the workflow, objections and operating burden. (`appointment-qualified-prospect-proof-01`, `appointment-qualified-prospect-proof-02`)

### Maintenance

For maintenance, use the new Python baseline successor to separate prerequisite observation from receipt collection and approval. The earlier runtime qualification remains useful, while the successor leaves collection and closeout blocked on their start decision. Reconcile the concrete owner inputs and retained pins before another broad run. Also rerun the focused test configuration where its generated review profile changed; a template correction and grouped dependency updates do not prove a passing combined suite.

### Parked

Keep broad launch, buyer-proof completion and installed staging-control acceptance parked. The orchestration driver and prepare phases now exist, but records integration and observed end-to-end release still have their own limits. Offline replacement work retains installed holds. The next wedge checkpoint remains a current owner email, free booking, isolation and recovery receipt accepted by its owner; neither support implementation nor another plan’s archive closes it.

<!-- plan-unit-ids: selection-f22e90d11a401ad91484bc3138e131f5df84da08e46463417632d75c7469c08b -->
<!-- SECTION: DAILY-PLAN END -->


<!-- SECTION: ACCOMPLISHED START -->
<!-- publication-digest: 4a34cd837534a2dbe5ebc68390d1ab18150bf2811b5394982f59009c79ca2948 -->
<!-- publication-revision: 705c3c6e02e54f918635a95b17a6e695 -->
<!-- accomplished-generated: 2026-12-24T13:38:41.171204+00:00 -->

## Update for 2026-12-23

Evidence captured on 2026-12-24 for this retrospective.

### Scope and evidence

The December 23 Pacific-time inventory contains 39 merged pull requests and none closed without merge across the two repositories checked. Thirty-five merges belong to the application repository and four to release orchestration. Thirty-two went into develop, four into main and three into other branches. Several were intermediate checkpoints for the same work, so this is a measure of activity rather than 39 shipped features. This account was reconstructed on December 24 from the completed day’s records.

### Support requests and recovery

Support intake gained a stable requester receipt and access to the same request after creation or retry. A delayed acknowledgement leaves the committed ticket readable instead of implying that creation failed. Attachment references are checked against the requester before admission, and new intake can be paused while existing history remains readable. Focused backend, frontend and accessibility tests support the implemented flow; the browser walkthrough, canary and production observation remain separate work.

Staff replies now have a review tied to the exact content revision and a durable delivery intent. Editing approved text requires another review, private notes remain internal, and a reply with an unknown delivery outcome is not blindly sent again. Portal publication can succeed independently of email delivery. Focused tests cover these contracts, while the reply package still defers supported database contention, canary and production observation.

Case lifecycle work added locked transitions, current-authority checks and history committed with the state change. Delayed commands can be rejected against the expected revision, and a retry after a downstream failure recovers the original result rather than creating another ticket or event. This package includes focused SQLite and MySQL two-connection concurrency evidence and was archived with canary observation still deferred. Its database result should not be borrowed as proof for every other support path.

### Release execution and visibility

Release orchestration gained the execution phase of the staging runner, connecting promotion, candidate build, rehearsal, migration, records and deployment observation. Follow-ups added only the disk removals already admitted for the release, another space check before promotion and early readiness checks before signing and before execution. An uncertain cleanup is held rather than automatically repeated. The procedure and orchestrator sides both advanced in source; this does not establish that an unattended staging release completed.

The release console’s first step now records each prepare or run action and its outcome, retaining a reference to captured output when that evidence is available. A cut-off action can remain visibly running, and failure to retain the initial record prevents it from starting. Read-only history makes terminal work available for the later console to display. The reported full suite passed with eight skips; this is tested action-history plumbing, not a completed console interface or a new deployment receipt.

### Protected staging qualification

Protected staging work connected first-install and rollback logic, process observation, paired-supervisor checks and replacement packaging. Isolated PHP-FPM and MySQL rehearsals exercised the handoff in progressively broader layouts. Runtime successors were separately registered on hold, and installed readback verified a disabled registration bundle on both guests. Boot-successor and history checks also gained focused tests. None of that activated services. The integration fixtures still model parts of ownership and launch, so these checkpoints do not prove the ordinary owner booking cycle or installed protected-release acceptance.

Relay work added disposable upgrade and rollback cycles with independent management checks. Three native guest cycles passed in the bounded rehearsal, while an earlier shared-process stress failure remains unresolved. Real installed application recovery and live activation still require separate qualification. A new attended shutdown-and-restart runbook likewise has offline helper tests only; it neither executes a shutdown nor establishes the cause of the earlier host incident.

### Billing and correctness follow-through

Staging billing routing now selects the intended database maintenance worker for new priority work, leaving existing Redis jobs untouched. Focused checks and a separate MySQL rehearsal support the change, but ten static-analysis findings matching the parent remain unresolved. No backlog processing or deployment was tested, and the maintenance worker’s capacity remains shared. That is a useful routing correction with a visible validation gap, rather than proof of live billing throughput.

A focused regression sweep corrected tax and dynamic-price handling of invalid monetary inputs, normalized imported product tags and rejected blank import mappings. It also tightened semantic version ordering, runtime identity validation, email-log normalization and the evidence needed to serve a published policy. These are bounded source fixes with focused regression results, not a fresh combined-suite or rollout pass. Pricing and tax container-audit regeneration remained unavailable in the reported checks.

### Remaining validation and the wedge

The React Doctor follow-up merged successive application and accessibility cleanups and refreshed the remaining-work inventory. Its latest recorded root scan is still 80 out of 100, with four frozen-snapshot errors and 1,770 warnings; sibling targets are unmet and dead-code analysis timed out. The plan remains open. The Appointment and prospect gates likewise remain open: none of the day’s release, support or cleanup merges supplies the reviewed owner email, free-booking, isolation and recovery receipt or consented buyer proof. (`asie-reviewed-receipt-closeout`, `appointment-qualified-prospect-proof-02`)

<!-- accomplished-unit-ids: selection-d2c3d3a76b4dafead9f28e4ad44e2c1c5926d6ee3d2dc7c2ea4e3587def3a6e7 -->
<!-- SECTION: ACCOMPLISHED END -->
