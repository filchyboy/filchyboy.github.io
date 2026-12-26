---
layout: post
title: "Daily Dev Log - 2026-12-26"
date: 2026-12-26
categories: [daily, build-in-public]
tags: [dev-tracker]
---

<!-- SECTION: DAILY-PLAN START -->
<!-- publication-digest: ff3c87c1824d9e7da589ad5149986505f1794e36324833e0194eb0e57fe38367 -->
<!-- publication-revision: 8471fcabacc84d5e806cc6453e133fa3 -->
<!-- plan-generated: 2026-12-26T13:48:11.481005+00:00 -->

## Today's plan

Yesterday’s plan looked for the ordinary owner email and free-booking receipt. The day’s changes address that journey more directly: owners gained a mail-server option, guest transactional email was corrected, and the ordinary staging release path was repaired. There is also a recorded bounded local acceptance for one appointment cancellation writer. I would make the first check the actual serving release and owner fixture, then follow the email and booking through their observable results. Source promotion and local acceptance are useful progress, but neither supplies the missing integrated owner receipt.

### Main Focus

First, reconcile the current application, assets, workers and configuration with the intended ordinary release. The mail-server and guest-email changes have staging backports, and the test-owner configuration has its own backport; confirm which of those changes is actually serving. The repaired plain CLI path keeps ordinary authorized staging releases separate from protected-installation qualification. Do not turn the unfinished protected scheduler work into a new prerequisite or request a new per-run permission window. Existing drift, data-safety and owner-fixture checks still apply. (`asie-staging-admission-and-fixture`)

With the correct owner fixture, save and test the chosen email service, then follow a free booking through creation and confirmation. The mail-server driver can establish server acceptance; it does not establish inbox delivery or reading, and an indeterminate send needs reconciliation before a resend. Record those states separately from the successful booking. Include the guest verification and lifecycle messages in the observation, because the new guest-email work is part of that same usable journey rather than a substitute for seeing it run. (`asie-booking-payment-confirmation`)

Use the two owners to check their own booking links, a refused unrelated-account attempt and the successful own-account read afterward. Bring lifecycle, recovery, replay and cleanup into the integrated receipt review. Keep the newly accepted W07 evidence at its recorded local scope: it is useful cancellation and locked-state proof, while the full writer contract and handoff remain planned. Appointment Operations still needs to accept the complete owner journey before Founder Operations can use it for a qualified buyer workflow. (`asie-two-account-isolation`, `asie-reviewed-receipt-closeout`, `agc-00-contracts`, `edp-appointment-owner-handoff`)

### Secondary Work

For secondary work, review the shared model gateway as a chat integration with explicit remaining callers. It now joins model choice, usage and spend settlement; some other product flows still send outside it. Reconcile the matching scheduled-settlement source and staging backports before calling recovery operational. The current tests use fake provider responses and disposable database evidence, so the next useful review is the actual deployed path and its receipts, not an assumption that every model call has moved or that a real paid call succeeded.

Keep independent support and identity progress visible. Later support resolution and privacy fixes have narrower current-authority and persistence proof, while the broader state-machine gate remains open. Identity recovery and privacy-record tests also improved their bounded evidence. Review those current results rather than carrying yesterday’s already-repaired test failures forward as permanent blockers. Internal prospect qualification and the draft offer can continue, but the seven-item prospect plan still needs the reviewed Appointment receipt and a consenting qualified participant before external claims. (`appointment-qualified-prospect-proof-01`, `appointment-qualified-prospect-proof-02`)

### Maintenance

For maintenance, preserve the gains from reusable test schemas and the leaner test startup without borrowing their timings as a platform-wide speed guarantee. The frontend now has a reported full active-suite pass after shared query-context and audit-workflow repairs; keep its skipped tests visible. Check monitoring and logging against their actual data sources, since dashboard display with simulated metrics is different from observing the running application. The new local CI and health screens can make those checks easier to inspect, but their test runs do not certify the live staging host.

### Parked

Keep full Appointment acceptance, external buyer proof, broad launch and protected-installation activation parked. The bounded W07 decision does not accept the whole handoff, and the successive browser-metadata attempts still ended in incomplete refusals. Neither a zero default in a refused receipt nor a successful offline fixture establishes complete discovery. Ordinary staging release authority remains separate from those protected-installation holds; the immediate wedge checkpoint is still the observed owner email, booking, isolation and recovery receipt.

<!-- plan-unit-ids: selection-1e10544276a1720510733a8b97922b12710c00a67081f94e2de5581e1b0c561b -->
<!-- SECTION: DAILY-PLAN END -->

