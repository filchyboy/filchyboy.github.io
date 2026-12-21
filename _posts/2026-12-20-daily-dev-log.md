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


<!-- SECTION: ACCOMPLISHED START -->
<!-- publication-digest: 46a1e7c9615b02e9a59f82d213e59783ae97693ae02e9bf9882eeaf54a78602d -->
<!-- publication-revision: 9950ace5478f452180e80954536549b5 -->
<!-- accomplished-generated: 2026-12-21T13:42:09.118186+00:00 -->

## Update for 2026-12-20

Evidence captured on 2026-12-21 for this retrospective.

### Scope and evidence

The December 20 Pacific-time inventory contains 69 merged pull requests and one closed without merge across the two repositories checked. The application repository accounts for 64 merges and the closed item; the orchestration repository accounts for five merges. Forty merges went into develop, five into main, two into staging and 22 into other branches. Several were intermediate checkpoints for the same work, so these are activity counts rather than a count of shipped features. This account was reconstructed from the completed day’s records on December 21.

### Admin dashboard integration

The privacy category workspace moved into the actual admin dashboard layout, following the previous day’s styling repair. The broader remediation then loaded existing page routes for privacy and DSR, registry and governance, commerce and billing, customer operations, scheduling, integrations and analytics. Those pages had been built but their route files were not loaded. This is an integration correction, not a new implementation of every underlying product feature.

Further work added the missing DSR operator, DSR export and FinOps pages, preserved the existing media destination and kept the cognitive workspace on its permission-aware exception. Other admin pages stopped using the customer layout, and billing configuration screens stopped extending a nonexistent layout. Source tests and static checks vary by slice: some final route tests, frontend builds and visual checks remain pending. The merged routing work should therefore be read as progress toward a consistent dashboard, not proof that every page is accepted on staging.

### Capability governance

Capability-governance work tightened current role-membership checks and added revocation coverage to the relevant page and owner flows. The change preserves separately permission-owned financial and transfer results rather than treating one role as universal authority. Its scope is those governance paths; it is not a whole-platform authorization closeout or an installed acceptance result.

### Appointments and release preparation

Staging work promoted application revisions, retained reviewed migration outputs from a passed rehearsal and recorded another candidate admission. A release preflight also stopped for insufficient guest space, prompting explicit records for proposed removal of older rollback copies while preserving the newest copy. Those records do not themselves delete anything, and a promotion or admission is not a deployment receipt. The ordinary owner email, free-booking confirmation and booking-link isolation observations remain open. (`asie-staging-admission-and-fixture`, `asie-booking-payment-confirmation`)

### One-touch release foundations

The one-touch release design advanced across both repositories. The orchestrator gained read-only environment checks and a dedicated release workspace. The application gained an upfront space plan across the release’s storage needs, maintenance-timer handling and an explicit old-image cleanup command. The space plan removes nothing, and the recorded checks do not establish a successful live run of the new path.

A separate source change introduced the release-envelope record, verification and single-use binding, retaining immutable verified bytes so later callers cannot change what was covered. Nothing consumes that envelope yet; existing admissions and releases continue through their existing contracts. This is a foundation for reducing repeated coordination, with admission and grant integration still ahead, rather than completed unattended deployment.

### Deployment and recovery qualification

Deployment engineering also integrated offline writer and recovery work and extended the protected release fixtures. The retained exercises cover restart, interrupted SQL outcomes, recovery without repeating an uncertain write and additional cooperating service controls. Disposable databases and modeled authority remain part of their scope. Physical independence, production enrollment, complete installed writer coverage and the integrated acceptance cases remain unqualified. Intermediate feature-branch merges are checkpoints within this work, not separate live releases.

### Focused application tests

The focused test sweep repaired Affiliates token-API setup and application responses, with a recorded suite of 132 tests and three skips. COPPA changes updated authentication and tenant setup, then aligned the remaining fixtures with existing consent-preservation and redacted-response behavior. Email tests now establish the account before creating tenant-owned records. The latter authoring records report syntax checks and leave their full focused suites and static gates pending; their intended repairs are not presented as fresh passing results.

### Orchestration reliability

In orchestration maintenance, a versioned undefined-names check was added to the required CI profile, with a pinned tool and explicit acquisition-failure handling. Older profile versions remain intact. A separate stale-view integration test now derives its observation time from the launch heartbeat instead of a fixed calendar date; its 27-test integration module passed. These are bounded reliability improvements, not evidence that a release ran or that the complete application test baseline is green.

<!-- accomplished-unit-ids: selection-ec249d6e89b54974d0da93bdeffa0fdb8843122feb33ce40b54d7f47a2effb7d -->
<!-- SECTION: ACCOMPLISHED END -->
