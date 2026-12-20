---
layout: post
title: "Daily Dev Log - 2026-12-20"
date: 2026-12-20
categories: [daily, build-in-public]
tags: [dev-tracker]
---

<!-- SECTION: DAILY-PLAN START -->
<!-- publication-digest: 728212b5fc3f27973a91da347b25d71871685fff4a636cb1d9d509483e19e4d8 -->
<!-- publication-revision: 647e9bdcbac84d56bdace4a777be1ad8 -->
<!-- plan-generated: 2026-12-20T13:34:52.562196+00:00 -->

## Today's plan

Yesterday’s plan put the serving release and ordinary owner booking cycle first. The December 19 checkpoint now reports a private deployment with readiness, retained data and the normal sign-in journey checked, but no booking-preferences journey. Later migration outputs and a new candidate admission are further progress, not proof that the later candidate is serving. I would start today by reconciling that release history with the staging owner, then turn the current verified release into evidence of an owner setting up email and a guest completing a free booking.

### Main Focus

First, establish which application, assets and workers are actually serving, and which current fixture, calendars and observation window apply. The retained private release result is useful evidence of its own window; it should not be silently carried forward to a later candidate. Ask the release owner for the applicable receipt and reconcile any difference before starting the journey. That keeps the next test tied to the system an ordinary owner would really use. (`asie-staging-admission-and-fixture`)

On that verified release, have the ordinary owner save and test transactional email, then follow a free public booking through creation and confirmation. Keep booking success and message delivery as separate observations, including a held or uncertain message. The point is to connect the owner’s configuration to a guest outcome, rather than infer a usable service from a settings page or a deployment receipt. Paid prepayment still needs its own amount and payment evidence. (`asie-booking-payment-confirmation`)

Use the same current owner pair for booking-link isolation: each owner’s successful own-account case, a refused cross-account attempt and the owner’s own read afterward. The earlier form probe and same-name offering tests are narrower evidence. Carry lifecycle, recovery and cleanup into the cycle’s remaining checklist so one successful booking does not close the whole journey. These checks make the wedge useful as an operation, not just as a demonstration. (`asie-two-account-isolation`)

### Secondary Work

Alongside that work, review the privacy category workspace as an operator would encounter it. The page is now mounted in the admin app and its styling uses the admin layout tokens; the two-theme staging visual check is still pending. Verify readable headings, controls and the actual available review actions before treating the interface as accepted. Source-level roster changes also leave missing owner coverage explicit, so a reachable page is not evidence that every category decision is ready.

For Email, trace one reviewed governance binding through its publication receipt and runtime selection, then review the Mailchimp tag-category preview separately. The new preview compares exact source tags with reviewed mappings and writes no contact data. Keep the real technical-issuer and import-consumer gaps visible; synthetic provider replies and focused database tests cannot close them. This is useful independent platform work, without inventing it as a prerequisite for the owner’s free-booking observation.

Prepare the prospect conversation only within the existing staging limits. All seven prospect-proof entries remain planned. Agree on the workflow, buying role, consent and validation question before admitting an external session, and retain the unresolved provider and recovery limits. The useful next commercial evidence is an observed workflow and its correction burden; neither the release checkpoint nor a large merge count supplies that evidence. (`appointment-qualified-prospect-proof-01`, `appointment-qualified-prospect-proof-02`)

### Maintenance

For maintenance, reconcile the repaired frontend and Python checks at the actual current source rather than repeat yesterday’s failure list. Admin combobox focus and keyboard operation were repaired, and the embedding endpoint now refuses a result count that does not match its input count. The broader Python qualification still lacks Linux and recovery evidence, while the category page still needs its visual check. Follow those bounded gaps instead of calling the whole baseline green.

### Parked

Keep broad launch and installed compliance acceptance parked. Notice now has explicit cold-history review paths, but its ordinary registered path still cannot claim complete history, and the installed source authority remains unqualified. Offline deployment and recovery exercises also retain their physical-custody and installed-operation limits. The next appointment decision remains the current release and owner cycle; these independent engineering results should remain visible without being promoted into customer acceptance.

<!-- plan-unit-ids: selection-cc54821e998487678bd6cd80816b8be38d3415914017f472c27e5c337de4e949 -->
<!-- SECTION: DAILY-PLAN END -->

