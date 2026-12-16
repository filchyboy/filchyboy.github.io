---
layout: post
title: "Daily Dev Log - 2026-12-15"
date: 2026-12-15
categories: [daily, build-in-public]
tags: [dev-tracker]
---

<!-- SECTION: DAILY-PLAN START -->
<!-- publication-digest: 1326ede28667dd94cbf960274bfdf8523b76ed91f237fa478beefee8c078595e -->
<!-- publication-revision: 537213f230404113b24c64434b996583 -->
<!-- plan-generated: 2026-12-15T13:36:33.569990+00:00 -->

## Today's plan

Yesterday's plan put the owner's email test, free booking and live booking-link isolation first. The current staging record still leaves those observations open. Newer source evidence adds a useful paid-appointment journey from an accepted invitation through the admitted owner account, with linked tests for the handoff and payment replay. Those tests exclude production providers and real recipients, and staging delivery remains unverified. I would use that progress to strengthen the regression boundary while keeping the next real owner observation at the top of today's work.

### Main Focus

I would start with the admitted appointment owner and the approved sandbox email setup. Verify the saved sender configuration, retain the booking-path test-send outcome and mailbox receipt, then observe the free booking and confirmation. Bind the observations to the release actually serving the owner pair, their bookable calendars and worker readiness for that window. The retained deployment receipt establishes assets and worker images; it cannot supply those later operating results. Separating provider acceptance, mailbox arrival and appointment confirmation would make the remaining failure, if any, concrete enough to act on. (`asie-staging-admission-and-fixture`)

Next I would complete the published booking-link isolation observation with both owners, including each owner's own read after the cross-account refusals. The passing form probe and local same-name offering tests are useful but narrower. New source tests also refuse waitlist actions after an occurrence is cancelled, while contact expiry now requires independently bound privacy evidence in a synthetic admission. I would retain those as focused controls, not substitutes for this live pair's booking, lifecycle and recovery record. Keep cleanup and expiry ownership attached to the same cycle until its receipts exist. (`asie-two-account-isolation`)

### Secondary Work

Alongside the technical cycle, I would prepare the OI-007 buyer evaluation: establish the participant's workflow, buying role, consent and validation question, then review the integrated staging limitations before admitting an observed session. All seven prospect-proof entries remain planned. The newly tested invited-owner and paid journey can inform that review, but it does not prove a buyer's outcome, objections or support burden. The useful next buyer checkpoint is an agreed, consented workflow with an explicit evidence boundary, not another synthetic completion counted as demand. (`appointment-qualified-prospect-proof-01`, `appointment-qualified-prospect-proof-02`)

I would give the independent publishing and customer-operations changes a separate release review. Reviewed page activation and expiry, independent translation approval and versioned product collections now have bounded implementation and test evidence. Campaign follow-ups can stop on a verified booking goal and respect a reviewed recipient-local delivery window. Service completion can require the verified customer's acceptance before an authorized settlement retry. These changes matter to operators in their own right. Review their migration, authority and rollout requirements before calling them deployed behavior; they are not prerequisites manufactured for the appointment wedge. (TV779, TV829, TV836, TV887, TV791, TV812).

### Maintenance

For maintenance, I would preserve the bounded build-guest kernel and Dagger continuity receipt and review the remaining environment decisions with their owners. That record verifies a running-kernel change and useful engine/workload checks; it does not compare cache contents, remediate the whole fleet or establish a staging release. Keep the separate application guest and outstanding environment work distinct. This avoids repeating a completed maintenance step while leaving its actual limits visible.

### Parked

I would keep installed release-selection enforcement and public-launch claims parked. The typed selection launcher is integrated source with focused tests, but its own receipt keeps installed registration, protected entry paths and signed-owner validation on hold. Source integration cannot grant a deployment window. For the sellable appointment journey, the next operating checkpoint remains owner email, free booking and booking-link isolation, followed by the remaining integrated recovery and cleanup evidence. Paid test progress and broader platform work do not close those gates.

<!-- plan-unit-ids: selection-618b809e86b8391ce62a57628e85d7e88fce9cace90f652e14a1cdf62cb02c4b -->
<!-- SECTION: DAILY-PLAN END -->


<!-- SECTION: ACCOMPLISHED START -->

## Update for 2026-12-15

The staging candidate picked up two owner sign-in fixes: hiding setup details no longer hides the sign-in page, and a mistyped setup code no longer discards the setup key on reload. A candidate was promoted and approved for one release. That was progress toward staging, not a verified installation or booking.

The Admin Shell migration checkpoint was integrated, matching all 132 current route patterns to tracking entries. The privacy-request timeline now distinguishes fulfilling a request from delivering the result. Development tooling also gained worktree-growth safeguards and isolated PHP static analysis from changes in the caller’s checkout.

These are source-verified changes. The installed release, free booking and confirmation, and two-owner isolation still need separate evidence.

<!-- SECTION: ACCOMPLISHED END -->
