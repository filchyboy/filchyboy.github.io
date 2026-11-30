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
