---
layout: post
title: "Daily Dev Log - 2026-11-29"
date: 2026-11-29
categories: [daily, build-in-public]
tags: [dev-tracker]
---

<!-- SECTION: ACCOMPLISHED START -->

## Update for 2026-11-29
*Written November 30. This covers selected verified merges from Sunday Pacific, not a full account of the day.*

The free appointment journey moved closer to a real staging test. After repeated failures to build the application’s configuration in staging, the deployment tool produced a candidate and that candidate received approval for one staging run. That matters because we can now prepare the two test businesses through the normal release process. It doesn’t tell us whether a customer can book or whether each business sees only its own records. Those are the outcomes the test is meant to prove. (`asie-staging-admission-and-fixture`, `asie-two-account-isolation`)

The booking-link review also got a small but useful fix: it now checks an offering’s name against the same length limits the server uses when saving it. An owner shouldn’t be able to review a link only to learn at save time that the name was never valid. The change merged, but the focused browser-facing and accessibility tests couldn’t run in the available toolchain. The paid offering publication test still has to show that the ordinary setup flow works. (`agc-02-publication-ui`, `agc-02-publication-proof`)

Separately, the staging team repeated its deployment control checks successfully and added tooling to prepare the records needed for a migration rehearsal. The tooling takes a manual step out of preparation; it doesn’t sign those records or run a rehearsal. That work can keep moving without making the first free booking test wait for the broader migration exercise.

<!-- SECTION: ACCOMPLISHED END -->
