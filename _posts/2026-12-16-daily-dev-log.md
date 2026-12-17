---
layout: post
title: "Daily Dev Log - 2026-12-16"
date: 2026-12-16
categories: [daily, build-in-public]
tags: [dev-tracker]
---

<!-- SECTION: DAILY-PLAN START -->

## Today's plan

Yesterday’s plan put the owner’s email test, free booking and two-owner isolation first. That order still makes sense. The change is that we now have a specific staging candidate approved for one release, and the source includes fixes for two ways owner setup could get stuck. I haven’t verified that this candidate is the one serving the owner pages. Today I’d put the work into one joined observation on that release and give the separate campaign and publishing changes their own review rather than adding them to the appointment checklist.

### Main Focus

Start with the installed version. Check that the app and worker agree on the approved release and that it is serving the intended owner pages. Have the owner complete sign-in, including recovering from a mistyped setup code without losing enrollment state. Then verify the saved sender configuration, retain the booking-path test-send result, and take one free appointment from the booking link through to the approved inbox. Record the booking outcome, provider acceptance and inbox arrival separately. If the appointment confirms but the message doesn’t arrive, there is still a valid booking. The next question is what happened to its original notice, not whether to create another appointment. (`asie-staging-admission-and-fixture`)

Use that same release for the two-owner booking-link check. Give each owner a normal success case, then verify that an attempt to cross accounts is refused without changing either owner’s result. Recheck what each owner can see afterward, and attach cleanup to the same record. The earlier form probe and local tests with identically named offerings are useful, but neither tells us what both owners will see on the installed system. If the release or the owner test window can’t be verified, record that precise gap and keep the exercise in preparation. (`asie-two-account-isolation`)

### Secondary Work

Marketing withdrawal now has a stronger controlled test: a send can reach a simulated provider before withdrawal and be refused afterward without another provider call, even on replay. The next useful step is a paired check through the hosted queue. One eligible message should reach the provider and the approved inbox; the queued message for the withdrawn recipient should be denied before the provider is called. An empty inbox isn’t enough to distinguish withdrawal enforcement from a delivery problem. Keep campaign rollout separate from appointment confirmation, which serves a different purpose.

Keep the independent publishing and customer-operations review moving. On a reviewed release, check activation and expiry, editorial approval and the product collection version an operator will actually see. Review campaign delivery windows and service-completion handoffs with the same distinction: a saved configuration, a test result and a customer outcome are different facts. (TV779, TV829, TV836, TV887, TV791, TV812)

In the separate refund review, check a customer with two requests. The earlier completed refund must remain visible as money returned, while the later unverified request stays on the operator’s list. The older refund shouldn’t clear attention for the newer one.

For the buyer evaluation, use the stronger appointment evidence to sharpen the question, not to claim an observed outcome. Agree on the participant’s workflow, buying role and consent before admitting a session. Keep paid booking on its own line of proof: verify the amount the customer sees against the amount payable and check that an unresolved amount cannot proceed to payment. Neither a paid fixture nor an interview closes the free journey. (`appointment-qualified-prospect-proof-01`, `appointment-qualified-prospect-proof-02`)

### Maintenance

The Admin Shell route inventory is aligned with its tracker, and routing checks ran against the integrated source. The installed interface and a rollback that preserves assignment history are separate questions. Rehearse a compatible application rollback or a forward recovery before calling the migration reversible. A downgrade that only worked after a disposable history row was removed doesn’t prove that. Keep heavy local builds behind the storage checks and favor targeted verification when it can answer the same question.

### Parked

Keep broad rollout, paid-journey acceptance and public launch claims parked. If the free booking, confirmation or two-owner check stops short, record the missing observation and make it the next decision instead of widening the scope.

<!-- SECTION: DAILY-PLAN END -->

<!-- SECTION: ACCOMPLISHED START -->
<!-- publication-digest: b69bdf58fc30378db31917bb0898f18e74bf53625c46ba672f7a5801b6707be1 -->
<!-- publication-revision: 180dcbbcbde84ad4866b6d3dd049fe66 -->
<!-- accomplished-generated: 2026-12-17T13:44:04.247610+00:00 -->

## Update for 2026-12-16

Evidence captured on 2026-12-17 for this retrospective.

Reconstructed December 17 from December 16 Pacific-time records. Across the two repositories checked, the review found 89 merged pull requests and one closed without merge. Of the merges, 81 targeted the main development branch, two targeted staging and six targeted other feature branches. These are activity counts, not 89 shipped features. In particular, staging promotion makes a candidate buildable; it does not establish that it was built or deployed.

Appointment operations. Refund reads now distinguish a latest request from evidence that money was returned. A request without its own completion evidence stays in processing and attention even if an earlier refund settled. The operations CSV deliberately keeps raw latest-request status under a new v2 contract, which requires the existing export category reviews to be re-reviewed. Reported focused and isolated-database tests support the contract change; they do not prove a live provider refund. The owner email, free booking and booking-link staging observations remain open. (appointment-operations-csv-v2).

Checkout and stock. The payable total is withheld until the required tax decision and shipping choice are bound, and payment paths refuse an unresolved total. Tax operators gained reviewed admission, revocation and current-decision listing, with an appointment worked example. Those commands do not decide the underlying tax facts. Inventory also retains each checkout line's tracked or untracked decision so a missing hold cannot be excused by a later missing price projection. These are source changes with distinct validation and rollout limits: the original totals work still records incomplete baseline comparisons, and a worked example is not a live admission. (TV770).

Session recovery. Admin pages gained a confirmed session-ended cover and a sign-in return path, while a visible open console can keep its session active. The later cover repair also hides the underlying private content. Backport and staging-promotion records retain focused tests and matching source patches, but explicitly say that merging does not build or deploy the candidate. This helps prepare the next owner session without supplying its serving-release or booking receipt.

Scheduling. Capacity edits gained a reviewed impact bound to the occurrence and current commitments, refusing reductions below live holds. Single recurring-event changes can preserve Calendar reservations and retain booking-holder responses across later moves. The response work merged first into the recurring-event branch and is grouped here once. Resource and waitlist integration, unsupported commitments, concurrency and staged rollback remain release gates; earlier test results cannot be promoted into current installed acceptance. (TV753, TV748, TV754).

Service and live sessions. Weather-related visit pauses can show a customer an attested reason and let Bookings own the new time, with fresh customer confirmation before Service reconciles the revision. The weather reference is a manager attestation, not an automatically validated forecast. Session questions also gained an assigned moderation queue with limited attendee views and exact retry history. Both implementations retain broader browser, concurrency, staging and rollback work; neither establishes a live customer visit or an external messaging service. (TV898, TV907).

Marketing and Orders. The sales handoff can bind a verified person's explicit consent and a reviewed operator acknowledgement to an existing CRM deal. The offline-purchase pilot can verify signed evidence and withhold linkage when current eligibility or attribution permission is missing. Both are default-off pilots requiring further source, provider or release qualification. Independent fraud review can separately keep an order's fulfillment held; it changes no payment and supplies no automated risk score. Local tests are useful progress, not a live CRM acknowledgement, purchase or fulfillment result. (TV795, TV892, TV870).

Evidence and privacy. A data request can no longer be marked fulfilled through the reviewed controls without a durable witness of the requested effect. The retained tests include known inherited failures, so this is not a claim that the whole request lifecycle is accepted. A new historical owner-assignment reader verifies its own stored publication evidence, but it is not integrated with the export and does not establish a complete owner roster. Tenant-bypass audit fixes also keep rollback from suppressing the next durable record and preserve distinct reasons.

Admin and currency work. The Admin Shell continuation added narrower route, authority and assignment-history checks, with installed interface and rollback questions kept separate. Currency administration moved toward stored operational data and explicit unavailability instead of unsupported endpoint results, and deferred detection carries the user's account context. The original currency implementation records still leave core PHP tests and database checks unrun. Later fixture and diagnostic repairs are additional source work, not evidence that those missing gates passed.

Checkpoint qualification. The Linux work progressed through isolated service groups, signed dispatch, detached custody communication and recovery after process loss. Later paired-guest runs retained signed claim outcomes across restart and left lost replies pending unless exact completion evidence existed. Measured terminal requests met the existing deadline in those runs. The controller still survives, external custody is simulated, and installed enrollment and physical independence remain unverified. These are bounded fixture results, not permission to claim the production release-selection path is enforcing them.

Local maintenance and verification also improved the storage review path: browser-capture receipts can be reconciled across registered worktrees before cleanup candidates are selected. Incomplete or conflicting evidence keeps a resource retained, and an old audit is not authority to remove it. This is a maintenance control; no storage deletion or reclaimed-capacity result is claimed here.

<!-- accomplished-unit-ids: selection-b792853572cd5699dcbde917df9ec865a7f6cf3f6dec257ccb7133ed8a8fb968 -->
<!-- SECTION: ACCOMPLISHED END -->
