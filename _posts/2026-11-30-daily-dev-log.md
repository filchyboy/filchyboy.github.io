---
layout: post
title: "Daily Dev Log - 2026-11-30"
date: 2026-11-30
categories: [daily, build-in-public]
tags: [dev-tracker]
---

<!-- SECTION: DAILY-PLAN START -->

## Today's plan
*Prepared November 30 as a manual recovery of the missing morning post.*

The first priority today is to carry a free appointment from a business owner’s setup through a customer’s booking and back to the right calendar. The staging configuration release and creation of two test owners have now been reported. The first owner could sign in, but the onboarding flow stopped before they could finish setting up a location. I’ll keep the focus on verifying that correction in staging, then running the same journey for both businesses. The result has to show both that the booking works and that neither business can see the other’s records. Retiring the test accounts and removing the temporary permission are part of that proof. (`asie-staging-admission-and-fixture`, `asie-two-account-isolation`)

Paid appointments have a separate next step. We need to run the booking-link checks in the right toolchain, then show that a business owner can publish an offering at the intended price, that retrying does not create a duplicate, and that an outdated price does not leave behind a partial offering. That gives us a concrete publication milestone without implying that a customer payment or refund has already been verified. (`agc-02-publication-ui`, `agc-02-publication-proof`)

The migration rehearsal remains its own line of work. Its preparation tools are in place, but it still needs a candidate that actually contains migrations and an approved run. Keeping the rehearsal and the booking test separate makes it easier to see exactly what each has proven.

<!-- SECTION: DAILY-PLAN END -->

<!-- SECTION: ACCOMPLISHED START -->
<!-- publication-digest: 05b2ad707b826e0c8c9b38409bfa6c1959ae1a0e1c8cd3e3a8a801a6c085609a -->
<!-- publication-revision: 937301ddbcbf48d88e9d711632c5a6d0 -->
<!-- accomplished-generated: 2026-12-01T16:14:10.602201+00:00 -->

## Update for 2026-11-30

Evidence captured on 2026-12-01 for this retrospective.

### The day in context

Yesterday’s published recovery plan put the free appointment journey first, with paid-offering publication and the migration rehearsal as separate follow-through. The day’s records show real movement on the setup and email obstacles, alongside substantial work elsewhere in the platform. This retrospective uses the completed November 30 Pacific-day activity from the product and development-tooling repositories. It groups related fixes and staging backports together; a merge is evidence of integration into its named branch, rather than a separate customer outcome.

### Appointment setup and verification

I worked through two practical obstacles to setting up the first appointment. The staging sign-in configuration was corrected so a signed-in test owner could reach the owner APIs, and the booking-links page was rebuilt using the shared design system to give fields and publication actions the same visible controls as the rest of the application. The staging adaptation initially covered its free-only version; the paid controls on develop were a different source state. The release records report the sign-in configuration deployed, while the UI admission records identify the candidate to run. Those distinctions matter: they describe progress toward the journey without establishing that two unrelated businesses completed it. (`asie-staging-admission-and-fixture`)

The visitor’s verification email then became a concrete blocker. The chosen response was to make real transactional email available in private staging rather than count a manually issued verification link as delivery; that alternative fixture proposal was closed without merging. The day’s sequence added the email connection route, transport tooling, a reviewed activation switch and its staging backports. A later record reports the activation configuration released, but its review did not have the native release receipt. I can report the implementation and that operator-reported state; successful visitor delivery, confirmation and the rest of the appointment still need their own observed evidence. (`asie-staging-admission-and-fixture`)

The staging fixture also gained a temporary administrator setup path so the required email service can be attached to each test business. Follow-up changes tightened account scoping and retirement behavior, with focused tests recorded on both branches. That is preparation for the test, rather than proof that the service was configured or the visitor completed a booking. The closeout still includes pausing the test links, retiring the fixture identities and withdrawing the temporary setup permission. Cleanup is part of demonstrating the bounded journey, not work to leave implicit after the successful screen. (`asie-staging-admission-and-fixture`)

The appointment records also capture acceptance of the historical local signed-verification and grant evidence. That resolves a narrower evidence decision, not the whole appointment authority contract or the integrated customer journey. The broader acceptance and execution holds remain recorded, so I’m retaining the useful accepted result without treating it as permission for a new staging run.

### Preserving existing booking promises

Existing booking promises advanced on a separate path. Imported checkout recovery now preserves the original deadline and checkout identity, and paid completion can fulfill the original imported promise while retaining the original payer and provenance. The records include focused and native-database checks. These increments avoid losing an existing customer’s reservation history during migration; they do not finish public imported payment creation, customer-facing continuity or the whole migration checkpoint. I’m keeping them distinct from the first ordinary appointment journey.

### Product evidence and development closeouts

The conditional-visibility work reached its recorded development closeout after server, native-database and mounted-browser qualification, including fixes to preview contrast and interrupted operator reload. The original venue-topology evidence milestone also closed by reconciling its already accepted publication, editor, version-stability and occupancy evidence. These are meaningful completions within their recorded scopes. The venue entry explicitly records historical results rather than a new runtime run, and neither closeout supplies production rollout or acceptance for unrelated product areas.

### Support and campaign safety

Support attachment import now checks current ticket ownership before returning an existing attachment or starting download and scanning. The refactor retained its safety checks and recorded 43 passing native-database cases with clean scoped complexity analysis. The point is to keep stale or incomplete ownership from using the ordinary import path. Database rollback still cannot undo an already stored filesystem blob, and the wider transfer workflow remains outside this qualification. Separately, the proposed post-resolution dispute follow-up was documented; it was not implemented or exercised with customers.

Campaign email gained two complementary controls. Complaint and bounce feedback can hold a matching campaign before another provider call while repair retains the original intent. The provider-failover work permits one separately admitted alternate only after a definite qualifying non-acceptance; an unknown result remains held, and accepted work is not sent again. Both changes have recorded focused and native-database qualification. They are campaign capabilities with their own authority and evidence, rather than proof of live-provider delivery or permission to retry the appointment’s transactional email.

### Native customer-data workflow checkpoints

The native customer-data work addressed a recurring interruption problem: an older read or command callback must not replace the contact currently selected. The checkpoint sequence repaired contact detail, merge review, provenance, history and lineage views, and made Retry refresh reads after an unconfirmed CRM push instead of submitting another push. The branch records include mounted-browser and accessibility evidence. These PRs merged into their named feature branches, so I’m reporting qualified development checkpoints rather than claiming that the native migration is integrated into develop or serving users.

### Release preparation and remaining gates

The deployment branch was brought to a pinned develop tree after a drift review, making a migration-carrying candidate possible for the separate rehearsal. The workflow now requires fixes to enter develop before staging backports or promotions. This is a source-history and preparation milestone: merging the candidate does not apply its migrations. The native rehearsal still needs its specific approval and admission evidence. I have not turned the day’s backports, cache-pin changes or source promotion into additional releases.

The offline primary-loss rehearsals preserved two different outcomes: one run reconciled an already committed result on retained storage, while another observed no effect or receipt after restart. Keeping those cases separate prevents a successful rollback example from becoming permission to retry every unknown result. The browser-agent qualification also remained held: its new diagnostic isolated the startup incompatibility but did not repair it or consume the pending run. These records narrow the next engineering questions without claiming installed recovery or a successful browser qualification.

### Further planning and maintenance

The day also documented a governed temporary-identity lifecycle and the removal of fixed test fixtures, and assessed possible MCP extensions while preserving the existing external-surface boundary. Those are plans and design decisions. Development-only appointment-cancellation admission, by contrast, gained implementation and bounded qualification while external release stayed read-only. A private publication-history prototype gained regressions for byte-distinct title changes, and a small page-width restore reconciled a staging difference. This broader work belongs in the account of progress, with planning, isolated qualification and shipped behavior kept distinguishable.

<!-- accomplished-unit-ids: selection-61e37c71d7cdb9d235e8a15faf1c563240a7784493e482a8371872c4d33d9022 -->
<!-- SECTION: ACCOMPLISHED END -->
