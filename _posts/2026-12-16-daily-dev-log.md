---
layout: post
title: "Daily Dev Log - 2026-12-16"
date: 2026-12-16
categories: [daily, build-in-public]
tags: [dev-tracker]
---

<!-- SECTION: DAILY-PLAN START -->

## Today’s plan

The appointment journey is the first thing to prove. The next staging candidate was approved for one release. That tells us which version can go out, not which version is installed or whether a customer can book and get a confirmation.

Start by confirming the app and worker are on the same approved release. Then verify that an owner can recover from a mistyped setup code, and run one free booking through to the approved inbox. Record the booking, provider acceptance, and inbox arrival separately so a missing email doesn’t obscure what worked. (`asie-staging-admission-and-fixture`)

On that same release, check that each of two owners can use their own booking link and that cross-account attempts are refused. Tie cleanup to that run. Keep paid booking and prospect sessions separate: neither should inherit a pass from the free journey. (`asie-two-account-isolation`, `appointment-qualified-prospect-proof-01`, `appointment-qualified-prospect-proof-02`)

The Admin Shell route inventory is now aligned with its tracker. The installed interface and a rollback that preserves assignment history still need proof. Keep wider rollout out of this cycle.


<!-- SECTION: DAILY-PLAN END -->
