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

Reconstructed December 16 from the full December 15 Pacific-time merge record. Across the product and development-orchestrator repositories, 129 pull requests merged: 121 into the main development branch and eight into other branches. Two closed without merging. All 129 merges were in the product repository. These are measures of engineering activity, not counts of features shipped. The highlights below group related changes and distinguish merged work from what was observed in a running release.

### Appointments and staging

The owner sign-in path now stays available even when setup details are hidden, and a mistyped setup code no longer discards the enrollment key on reload. The next staging candidate was selected and received signed approval for one release. The next verification can start from that exact candidate rather than repeating selection. We still need to see the app and worker serving it, verify each owner’s booking link with both accounts present, and follow a free booking through to the approved inbox. Booking confirmation, provider acceptance and arrival in the inbox are three different observations. (`asie-staging-admission-and-fixture`, `asie-two-account-isolation`)

### Consent and customer follow-through

Marketing withdrawal now reaches eligibility and delivery checks rather than relying on an older positive flag or a previously valid signup. The scoped tests reached a counting provider stand-in before withdrawal, refused the same recipient afterward and avoided another provider call on retry. Database contention was tested separately. The remaining proof is a matched hosted run: an eligible queued message reaches the approved inbox and a comparable withdrawn message never leaves the application. Topic preferences were also added; choosing a topic does not stand in for consent to send.

For an overdue service intake, an operator can flag the case, a different manager can take ownership and approve the exact notice, and a signed-in customer can acknowledge it. Publication and acknowledgment are recorded separately. The public privacy-request timeline likewise distinguishes fulfilling a request from delivering the result. Both changes address a familiar failure: the business’s record can say work is complete while the customer’s last step is still outstanding.

### Commerce, stock and billing

The issued-invoice payment flow moved beyond card tokenization. It now covers selecting the invoice, paying it, and checking the outcome, with a recovery path when the result is uncertain. Checkout separately requires evidence of a decline before offering a fresh payment attempt. A timeout is not permission to charge again. Usage events now require a billing-account identity rather than substituting a user identity. Currency administration was corrected to show stored figures or explicitly say an operation is unavailable instead of returning invented results.

The returns work now authorizes eligible items from delivered orders without implying the goods were received or money was refunded. Inventory gained controlled lot and serial receipt, quarantine and disposal, with a different manager reviewing the disposal proposal. Related changes covered stock reservation, independent review of exceptions and reconciliation across locations. Reserving, moving, receiving and disposing of stock no longer have to be inferred from the same status.

### Publishing, events and operations

A publishing administrator can preview a shared footer and publish the reviewed revision across one owned site without partially switching pages. A separate byline change lets the author consent to attribution on the exact post revision; it defaults off. Events added private attendee feedback with a minimum response threshold before aggregate results are released. That threshold does not make individual responses anonymous to administrators.

The Admin Shell checkpoint integrated the current development work and matched 132 route patterns to 132 tracking rows. That resolves an inventory discrepancy; it does not pass all 132 routes in a deployed build. Installed checks and a rollback that preserves assignment history remain separate release work. PHP static analysis now isolates the revision under review, and worktree creation has new disk safeguards. These protections reduce avoidable disk pressure and make it clearer what was tested. They do not establish that existing output has been cleaned up or that a large local build is safe to restart.

The most valuable next evidence is one installed appointment journey with an independently observed booking and inbox result, plus a hosted consent test that shows both what was sent and what was stopped.

<!-- SECTION: ACCOMPLISHED END -->
