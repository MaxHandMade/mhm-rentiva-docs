---
slug: rentiva-pro-v6.9.1-release
title: "MHM Rentiva Pro 6.9.1 — Reports ready for pay at pickup, and texts that keep their lines"
authors: [maxhandmade]
tags: [release, rentiva, pro, reports]
date: 2026-12-29T12:00
---


6.9.1 prepares Pro for the **Pay at pickup** payment type of [MHM Rentiva 6.9.0](/blog/rentiva-v6.9.0-release). **Update Pro before you turn that payment type on.** Pro 6.9.1 needs MHM Rentiva 6.7.0 or later, so you can update the two in either order. No database step runs. Licensed sites see a "6.9.1 is available" line under MHM Rentiva Pro on the Plugins screen; download the ZIP from your wpalemi.com account and upload it.

<!--truncate-->

## Revenue counts when the money is there

The reports, the customer figures and a vendor's activity count a booking that is paid at pickup **once its payment is marked**, not when the request is approved. Other bookings count as before.

The **Pay at pickup** setting now also says that vendor vehicles and transfers are paid as usual. See [Pay at pickup](/docs/core-configuration/payments#pay-at-pickup).

## Your texts keep their lines

The vendor agreement, the company address on statements and the statement footer no longer lose their line breaks when all settings are saved together, for example by the setup wizard. If a text already became one long line, add the line breaks again and save.

## PHP 8.2

Pro now asks for PHP 8.2 or newer, like MHM Rentiva itself since 6.7.1.

---

**Where to get it.** MHM Rentiva Pro is available from your [wpalemi.com](https://wpalemi.com) account. The previous update is in the [Pro 6.9.0 release notes](/blog/rentiva-pro-v6.9.0-release).
