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

