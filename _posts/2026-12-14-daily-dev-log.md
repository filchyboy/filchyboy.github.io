---
layout: post
title: "Daily Dev Log - 2026-12-14"
date: 2026-12-14
categories: [daily, build-in-public]
tags: [dev-tracker]
---

<!-- SECTION: DAILY-PLAN START -->
<!-- publication-digest: 2514fa8a1d7ba99a4954f08f99fa8559d28e32c844da15c81a2c9658886091bf -->
<!-- publication-revision: 6065764a448a48c0acf2ec065c307e40 -->
<!-- plan-generated: 2026-12-14T17:24:04.407641+00:00 -->

## Today's plan

This is a late recovery plan, based on a fresh December 14 observation. Yesterday's plan put the owner's email test and free booking first. The current staging record still leaves those observations and the live booking-link isolation result open. Meanwhile, newer changes address paid checkout resource checks, event cancellation notices and waitlist offers, alongside a substantial set of publishing tools. I would keep the appointment journey as the main focus while treating those merges as engineering progress with their own rollout requirements.

### Main Focus

I would start with the appointment owner and the approved sandbox email setup: verify the saved sender configuration, record the booking-path test-send outcome and mailbox receipt, then observe the free booking and its confirmation. The earlier release receipt verifies served assets and worker images, but the observation still needs the revision actually serving this owner pair, their bookable calendars and worker readiness for that window. Provider acceptance, arrival in the mailbox and a confirmed appointment are separate results. Retaining each one would tell us whether the first sellable journey works beyond a deployment check. (`asie-staging-admission-and-fixture`)

Next I would finish the published booking-link isolation observation with the admitted owners. The form-definition check passed in both directions, and local tests now cover two unrelated businesses publishing identically named offerings. Neither result proves the staging booking link or Appointment records are isolated. Record each owner's own result after the cross-account refusals, then carry the same cycle identity into lifecycle, recovery and cleanup evidence. The owner email and booking-link results are concrete next steps; the broader integrated staging receipt remains unfinished. (`asie-two-account-isolation`)

Before promoting the newer booking changes, I would ask the deployment owner to reconcile them with the active observation cycle. Paid-link checkout now checks the resources actually reserved, and event cancellation and the first claimable waitlist offer have purpose-specific notice paths. The old appointment senders have also been removed, with historical replay guarded. These are different paths, not proof of the free appointment confirmation. Their source validation includes simulated provider behavior; pending serialized jobs, rebuilt caches, old workers and the applicable tenant delivery approval need review before rollout. I would preserve the active pair rather than interrupting its unfinished evidence collection.

### Secondary Work

Alongside that technical cycle, I would prepare the buyer evaluation under OI-007. Confirm the participant's workflow, buying role, consent and validation question, then review the integrated staging limitations before admitting an observed session. All seven prospect-proof entries remain planned. A successful synthetic booking would be useful technical evidence, but the buyer's outcome, objections and support burden still need their own record. This preparation can proceed while the staging owner finishes its receipts; it cannot stand in for them. (`appointment-qualified-prospect-proof-01`, `appointment-qualified-prospect-proof-02`)

The independent publishing and campaign work deserves a separate release review. Public-channel search now has withdrawal-aware results; broken-link review can follow a repair through republication; crawler policy changes require a second publisher and current sitemap evidence. Editorial feedback is tied to a saved revision. I would review those changes against the intended host and release, including search-query log redaction, rather than treating local browser and database checks as a deployed site result. Campaign sender authentication checks and frozen-audience rehearsal also moved forward, but a passing readiness check or rehearsal does not authorize a send. These are useful operator improvements without making them prerequisites for the appointment wedge. (TV783, TV784, TV834, TV828, TV837, TV886).

### Maintenance

For maintenance, I would preserve the distinction between a qualified runtime image and the sessions actually using it. The revised package layer now enforces the required library versions, and a fresh PHP test image passed its checks. The retained report still has older interactive sessions and a separate guest maintenance decision. Workstation loader upgrades were verified too, while the local WordPress inspection covered only two installations and could not establish activation history. Coordinate session replacement with its users and obtain the hosted-site roster before widening either conclusion.

### Parked

I would keep public launch, paid-journey acceptance and broader automation acceptance parked. The paid checkout source fix is useful, but it does not supply payment, notification, calendar or worker recovery observations for this staging cycle. The next useful checkpoint remains the owner's email result, observed free booking and booking-link isolation, followed by the remaining integrated evidence. This late public plan also does not establish that the scheduled morning reporting handoff met its deadline.

<!-- plan-unit-ids: selection-4a8a398c8e8bb655579fef2020ec918214dc3f4e2f70a62917d5a09e3b214c8d -->
<!-- SECTION: DAILY-PLAN END -->


<!-- SECTION: ACCOMPLISHED START -->
<!-- publication-digest: 27569865d530be5e5c5a2c5f0635ca4ed712d84bde89d17e9488931e9f4dbc76 -->
<!-- publication-revision: f8a38e5ec3ab424191a60aa3d1358a7b -->
<!-- accomplished-generated: 2026-12-15T13:42:23.948980+00:00 -->

## Update for 2026-12-14

Evidence captured on 2026-12-15 for this retrospective.

Reconstructed December 15 from December 14 Pacific-time records. Across the two repositories checked, the review found 113 merged pull requests: 109 into the main development branch and four into feature branches, with none closed without merge. These are activity counts, not 113 shipped features. The highlights below group related implementations, follow-up corrections and controlled proofs; source integration, deployment and customer acceptance remain separate.

Appointments and the buyer handoff. The invited buyer can authorize the reviewed contract, and the accepted invitation can complete into the admitted owner account. A linked synthetic journey then exercises a paid appointment, payment replay and denial to an unrelated user. That is meaningful end-to-end engineering progress across the owner handoff. Production providers and real recipients were excluded, and staging delivery remains unverified. It does not supply the still-outstanding owner email test, free booking or live booking-link isolation receipt.

Booking controls also moved forward. Waitlist joins, promotion, conversion and delivery now require a scheduled occurrence, preventing an offer from surviving cancellation. Contact expiry rechecks one admitted contact against independently bound privacy evidence. The retained tests support these narrower controls; the expiry admission is synthetic and production remains unbound. Neither change completes the wider lifecycle, recovery and cleanup evidence for the current appointment cycle.

Classes and instructors. Incomplete private single-occurrence drafts can be resumed and completed into a free class before separate publication. A named teacher can receive expiring preview access without publication or roster rights. Instructor offers now reserve individual commitments; an accepted substitute replaces the original while retaining the original reservation until acceptance. A separate SQLite journey exercised free-class publication and enrollment, with version-bound booking and series enrollment still open. These are source and controlled-test results, not a live class or instructor acceptance.

Publishing. Page-address changes can be previewed, published and reversed against the release, with old paths redirecting to the current one. Reviewed activation and optional expiry can restore an earlier release without overwriting a newer manual publication. The owned database/browser checks exercised those transitions and races. Classification also gained an accessible public archive, and responsive crops bind the selected image treatment to its reviewed revision. Those bounded proofs do not establish production rollout. (TV778, TV779, TV831, TV830).

Localized publishing now pairs a reviewed translation with its source at one canonical URL, with independent translation approval checked before release. A follow-up preserves saved review decisions during migration replay and refuses rollback over populated decisions. Product collections bind a page to a versioned category membership while reading current eligible offers, and site templates can transfer only an approved structure into isolated drafts, leaving original content behind. The retained local and owned runtime tests are engineering qualification; field validation and deployment remain separate. (TV780, TV829, TV836, TV832).

Campaign preparation. Editors gained reviewed links tied to an admitted public release, personalization checks against the approved recipient snapshot, and preview findings before a test send to a verified test recipient. Provider acceptance remains distinct from inbox placement. Operators can reconcile conflicting lead-source signals or leave the origin unresolved, and compare campaign calendar collisions before selecting priority. A click is not attribution, and calendar placement grants no send authority. (TV840, TV792, TV838, TV889, TV891).

Recipient safeguards. Additive suppression imports and reviewed address quarantine now participate in marketing delivery checks. Releasing a manual hold cannot override consent or suppression. Reviewed seller offers can select an admitted recipient language, while recipient-local windows defer closed or unknown recipients and recheck before provider entry. A separate frequency policy requires independent approval for an extra qualifying marketing contact. These changes preserve existing transactional and consent boundaries; local and disposable database tests do not demonstrate a production send. (TV846, TV890, TV845, TV791, TV790).

Lifecycle follow-up. A verified booking confirmation can end an opted-in enrollment before another draft is created. Confirmed exits can supply a reviewed re-entry cooldown. Authenticated engagement can select one internal next step, and replacing an active lifecycle now requires an explicit disposition for waiting work, preserving completed drafts and recovery history. Campaign holdouts can also keep the control cohort out of the original send and report the cohorts separately. None of these decisions grants a send, and separate cohort counts are not a causal lift result. (TV887, TV888, TV794, TV843, TV893).

Service work. Technician time can be recorded per completed milestone and approved by a different manager. Quality findings require correction evidence and a later manager reinspection before closure. A verified customer can accept the exact completion summary before an authorized settlement retry; rejection or changed evidence keeps the gate closed. These paths preserve approved labor and inspection requirements together. Reported local tests and recovery checks support the implementation, not an actual customer acceptance or payment. (TV861, TV813, TV812).

Service operations also gained reviewed urgent triage with independent assignee acknowledgement, customer-asset registration backed by verified case evidence, and remote-resolution review that can instead record dispatch need. Overloaded runs can be offered to a replacement who must accept before ownership changes. A separate assignment repair now rechecks current actor and grant authority through the transaction. These are bounded tenant-scoped controls with local test evidence; they do not establish a production dispatch, visit or customer outcome. (TV858, TV863, TV894, TV808).

Billing and measurement. Invoice email can retain a revision-bound confirmation and reconcile the original delivery attempt, keeping provider acceptance separate from delivery and uncertain results blocked. Usage processing now commits its receipt with the economic rows so a later cache or dashboard failure cannot turn one committed charge into a failed result. A disabled checkout-referral pilot and controlled browser comparison added payment-replay evidence, but simulated host hints and purchases do not prove real customer acquisition. (TV933, TV142).

Qualification and maintenance. Tenant-exit tests showed that unrelated accounts using the same idempotency value cannot read or change each other's package; actual-tenant admission and full audit acceptance remain open. Platform audit fixes also preserve transaction receipts, retire unsupported actions and label heuristic scores as heuristics. The build-guest maintenance receipt records a running-kernel upgrade and Dagger workload continuity while keeping cache-content and wider fleet limits explicit. These are distinct kinds of evidence, not one claim that the platform is fully remediated.

Release selection progressed through typed factory and launcher integration, with focused source tests and explicit remaining installation requirements. Its own current record keeps installed registration, protected entry paths and signed-owner validation on hold. The distinction matters: merged launch code is preparation for admitted operation, not evidence that the production selection path is enforcing it.

<!-- accomplished-unit-ids: selection-1e062acb0f8a61996cee5621b64776a7a4adbdff7e403069bfd102c109ca9120 -->
<!-- SECTION: ACCOMPLISHED END -->
