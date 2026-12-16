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
