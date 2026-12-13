---
layout: post
title: "Daily Dev Log - 2026-12-12"
date: 2026-12-12
categories: [daily, build-in-public]
tags: [dev-tracker]
---

<!-- SECTION: DAILY-PLAN START -->
<!-- publication-digest: 22c778f1ae81d4079c271f816dac0b04b99aa5e87f33f5ef298039fb33e12262 -->
<!-- publication-revision: 41b9106e32244a9c81d9c8089af9be67 -->
<!-- plan-generated: 2026-12-12T16:22:02.832411+00:00 -->

## Today's plan

This is a late recovery plan, prepared from a fresh observation after the scheduled morning window. Yesterday's plan asked for the actual owner sign-in handoff and first journey. Later records now establish deployed self-sign-in for both owners of a replacement pair and a passing form-definition isolation probe. Those are useful operating results. The next appointment question is narrower: complete the booking-link isolation checks and verify the owner's transactional email setup before observing the public booking flow. The email settings candidate is promoted and admitted for release, but those records alone do not establish its deployed behavior.

### Main Focus

I would begin with the appointment owner and reconcile the current cycle and running email-settings image with the exact release receipt. Then review the owner's configured sender and booking-path test-send result before attempting the booking verification flow. The new page addresses an actual dependency: booking uses the account's own transactional email service, with no platform fallback. Keep credentials outside the reporting record and distinguish a successful test send from a completed booking. This avoids repeating the already observed sign-in work while keeping the next usable customer outcome concrete. (`asie-staging-admission-and-fixture`)

I would run the drafted booking-link isolation observation only within the admitted cycle and owner scope. The earlier passing probe covers form definitions, including refusal in both directions and preserved own-account reads; it does not cover Appointment records or public pages. Retain the booking-link list and mutation refusals separately, then attach later booking, delivery, recovery and cleanup evidence to the same applicable cycle. The replacement pair and retirement cut-off also matter: a successful new sign-in must not erase the earlier spent-claim or retirement observations. (`asie-two-account-isolation`)

### Secondary Work

Prospect qualification remains a separate source-owned decision. I would record the intended buyer's workflow, buying role, consent and validation question, then explain which observed booking outcome the cycle can support and what remains outside it. All seven prospect entries are still planned in the captured tracker. Two successful owner sign-ins and a bounded isolation result give the conversation substance, but they do not supply a consenting participant, demand or acceptable operating burden. (`appointment-qualified-prospect-proof-01`, `appointment-qualified-prospect-proof-02`)

I would keep the independent Admin work visible through its actual qualification boundaries. Search, Audit, Security and Logging have advanced current session/account context, truthful unavailable observations and request retirement. Review each checkpoint's integration and current compiled evidence before deciding what can be accepted on an installed surface. Native Logging realtime and broader command workflows remain open. The mounted-request repair prevents stale client continuations; it does not undo a server command that already ran or create authority for another one.

### Maintenance

For maintenance, I would distinguish source regressions from operating proof. The publishing route fixture now enters its tenant context and satisfies current publication admission; its passing cases do not describe a new production publishing release. The selected-enrollment change now verifies retirement independently before allowing a writer, while installed protected ownership remains unqualified. The retained email handoff lint cleanup also has model-backed tests rather than native execution. Use those scopes when choosing the next check, without merging them into one system-wide acceptance claim.

### Parked

I would leave public launch and full journey acceptance open until the applicable email delivery, booking, isolation and recovery observations are reviewed. The completed form probe is one bounded result, and the email page's source and release admission still require their operating receipt. Preserve the cycle's retirement and temporary-admission cleanup obligations and keep wider Admin acceptance independent. This recovery report does not establish that the missed morning capture or private laptop handoff succeeded.

<!-- plan-unit-ids: selection-51ddc11193aba4c39522b1b2ca2dce8be3028a3092c7a9525f983198fe7cece5 -->
<!-- SECTION: DAILY-PLAN END -->


<!-- SECTION: ACCOMPLISHED START -->
<!-- publication-digest: 28d9a3d7d3ef19ffc1f4d8a5216ca3b73261022977b564abf7933d13d95aab94 -->
<!-- publication-revision: d585cd9443334527b5c29894ff09a487 -->
<!-- accomplished-generated: 2026-12-13T16:21:22.101412+00:00 -->

## Update for 2026-12-12

Evidence captured on 2026-12-13 for this retrospective.

Reconstructed December 13 from December 12 Pacific-time records.

The December 12 review found 89 merged pull requests and three closed without merge across the two repositories checked. Of the merges, 76 went into the main development branch. That is a measure of activity, not a count of shipped features: several PRs were checkpoints for the same work.

Appointments. We verified what the earlier email-settings release actually put on staging and strengthened the local tests for two unrelated businesses publishing identically named booking links. We also merged an option for staff to review requests on individual links. Self-service remains the default, and a request awaiting review does not itself reserve the slot. The next proof is still an ordinary owner configuring transactional email and a guest completing a free booking and receiving its confirmation. Neither the deployment receipt nor the local isolation tests prove that journey. (`asie-staging-admission-and-fixture`, `asie-two-account-isolation`)

We also settled what happens when a booking succeeds but its email does not. The booking stays confirmed. The operator needs to know whether the message is held or its delivery is unknown, and recover the original message without creating a second booking or blindly resending. Those are now explicit acceptance criteria, not a claim that the customer-facing behavior is live.

Publishing and customer operations. The sitemap workflow reached engineering closeout: an operator can see why a route was excluded, preview the complete XML, and verify the served revision after publication or a lost reply. Navigation gained a preview of the exact menu to be published and a way to verify undo. Form editors gained keyboard-friendly field reordering with a tested recovery path. Separately, the new retention dashboard lets operators compare cohorts, inspect monthly retention and see 12-month customer lifetime value. These changes merged; rollout remains a separate step. (TV732, TV777, TV698, UIAUD-013).

Bounded experiments. A local browser-tool test let a visitor inspect published appointment terms and available times without giving the tool authority to book. A separate test-only payment pilot showed how a buyer could recover the original receipt after a lost reply. Neither opens production access. The useful distinction in both cases is between helping someone decide what to do and giving a tool authority to do it.

<!-- accomplished-unit-ids: selection-0a1ab038dcddc179adf8dfe9ec0b008be2f464ab5d3012ab542d2f16a2db05ed -->
<!-- SECTION: ACCOMPLISHED END -->
