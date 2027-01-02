---
id: payments
title: Payment Configuration
sidebar_label: Payment Settings
sidebar_position: 4
slug: /core-configuration/payments
---

![Version](https://img.shields.io/github/v/release/MaxHandMade/mhm-rentiva?style=flat-square&label=version&color=blue) ![Docs](https://img.shields.io/badge/docs-premium_standard-0f766e?style=flat-square) ![Updated](https://img.shields.io/github/release-date/MaxHandMade/mhm-rentiva?style=flat-square&label=last%20updated&color=orange)

MHM Rentiva builds its financial operations on **WooCommerce**, the world's most popular e-commerce platform. This means you can use hundreds of payment gateways (Stripe, PayPal, iyzico, etc.) without any additional development.

---

## 💳 Payment Flow Scenarios

The system manages payments through two primary channels:

### 1. Frontend (Customer) Payments
All rental transactions made by customers on your website flow through the **WooCommerce** cart.
- **Process:** Customer selects a vehicle > sets dates > clicks "Rent Now" > product is added to cart > card details are entered on the payment page.
- **Critical Note:** When the customer completes payment, the WooCommerce order becomes "Processing" or "Completed"; accordingly, the MHM Rentiva booking is automatically set to "Confirmed".
- **Guests:** A visitor who is not logged in can book without an account. The booking form asks nothing extra; the name, email and phone from the payment page's billing details are saved on the booking.

### 2. Cart and Payment Page Look

The cart and payment pages show the booking steps and a summary of the rental (vehicle, dates, price breakdown) above the WooCommerce form. The amounts are labelled by what the customer pays:

| Where | Label | Meaning |
| :--- | :--- | :--- |
| Cart and payment page | **Due now** | The amount charged now (the deposit, or the full price; 0 for a [rental request](#pay-at-pickup)). |
| Booking summary | **Due at pickup** | The remaining amount paid when the vehicle is handed over. When the remaining amount is paid online, this row reads, for example, **Online by 24 December 2026 10:00** instead. |
| Thank-you page | **Deposit paid** / **Deposit to send** | The deposit row follows how the money stands: payment received, or bank transfer still to be sent. |

When the cart holds a rental together with other products, the payment options on the payment page use the accent colour of the deposit card. Theme developers: in that case the `--rvs-*` accent tokens are declared on `#payment`, so a theme reads them on `#payment` or on an element below it.

### 3. Classic Cart Page

When the cart holds a rental, MHM Rentiva shows WooCommerce's **classic** cart and payment pages even if your pages use the Cart or Checkout block, so that the booking steps, the deposit and the remaining amount are shown. A cart with only shop products keeps the Cart block, and an order without a booking still uses the Checkout block.

- **Setting:** MHM Rentiva > Settings > Payment tab > **Classic cart page** (on by default). Turn it off only if you have customized the Cart block itself.
- The classic cart stays in place until that cart is emptied.
- If your cart or checkout page uses a block, an administrator sees a notice on MHM Rentiva screens and the Plugins page explaining this. Click **Got it, do not show this again** to hide it; the choice is saved per administrator.
- With the setting off, the Checkout block can still list every payment method for a rental, but a method that is not allowed for rentals (see below) is refused when chosen.

### 4. Cash on Delivery Is Not Offered for Rentals

WooCommerce's **Cash on delivery** method is never offered for a rental: a deposit paid at the door is not a deposit, and what remains is paid at pickup anyway. This applies to any cart that contains a booking, including a mixed cart (one order has one payment method). Your store's own COD setting is not changed, so shop-only orders keep it.

- If cash on delivery is the only method enabled, the customer sees: "Cash on delivery is not offered for rentals, and no other payment method is set up yet. Please contact us to complete your booking." Enable another method (card, bank transfer) in WooCommerce > Settings > Payments.
- If a method is chosen anyway (for example in the Checkout block with the classic cart setting off), it is refused with "Cash on delivery is not available for a booking. Please choose another payment method." and no booking is made.

### 5. Guest Account Offer

While a rental is in the cart, a guest sees WooCommerce's "Create an account?" box on the payment page, even if your store setting for account creation at checkout is off. That store setting itself is not changed and other carts follow it. A guest who creates an account sees the booking in **My Account**; a guest who does not has no My Account page, so the thank-you page and the emails are where they see the booking.

### 6. Choosing the Same Vehicle Again

If the same vehicle is sent to the cart again with overlapping dates (for example the customer presses the browser's Back button and clicks "Rent Now" again), the new choice **replaces** the earlier line instead of being added next to it. The customer sees: "Your cart already held "Vehicle" for overlapping dates. It now holds your latest choice (date - date)." The amount is not doubled. A different vehicle, or back-to-back dates (one rental returned when the next is picked up), stay as separate lines.

If a cart still ends up holding the same vehicle twice for overlapping dates, the payment page does not blame another customer; it says: "Your cart holds "Vehicle" more than once for overlapping dates. Remove the extra line to continue."

When two customers race for the same dates, the one who loses sees a single message that the vehicle is no longer available for those dates. On the cart page the line is removed, with that reason shown.

### 7. Backend (Admin) & Offline Payments
Used for bookings created manually from the admin panel.
- **Cash Collection:** If you collect cash on vehicle handover, you can mark it as "Offline Payment" from the booking details.
- **Bank Transfer:** Works integrated with the "BACS" (Bank Transfer) method in WooCommerce. After a transfer order, the thank-you page shows a **Your transfer** card with the order number as the reference, the amount to send (the order total as WooCommerce charges it, including tax, coupons and fees) and the amount due at pickup. A logged-in customer uploads the transfer receipt from the booking in My Account (**Upload receipt**); a guest is asked to email the receipt, with the order number, to the shop's email address. The booking is confirmed once you approve the payment.
  - **Time to pay by:** while **Enable Auto Cancel** is on (Settings > Booking), the card also shows **Send by** with the time (the booking time plus **Payment Deadline (Minutes)**) and the sentence "If the payment is not approved by then, the booking is cancelled automatically." The customer's booking e-mail ends with the same notice, with date and time ("Send your transfer by: …"); it is added even when you edited the e-mail body, and also when you send the e-mail again from the booking screen. It is not shown for a transfer of the remaining amount, while auto-cancel is off, or for a booking that is not cancelled automatically (for example one you entered by hand as offline, or one waiting for a refund review).
  - **Your account details (since 6.10.0):** the confirmation e-mail and the booking in My Account also show your bank accounts, the reference and the amount to send, for the first payment and for the remaining amount.
  - **Receipt file:** JPG, PNG or PDF, up to 5 MB (or the server's upload limit, if that is lower). A larger file is refused with "The receipt is too large. The maximum size is 5 MB."
- **Unpaid orders:** An order that has no booking behind it (for example a payment page that was halted) cannot be paid, so no money can arrive without a booking.

![Bank transfer card on the thank-you page](/img/docs/screens/thankyou-transfer-send-by.webp)

*Thank-you page: bank details and the transfer card with "Send by"*

### 8. One-Page Booking {#one-page-booking}

Since 6.10.0. With **One-page booking** under **MHM Rentiva > Settings > Payment tab**, **Book Now** on a car with dates leads straight to the checkout page. There the customer chooses the dates and the extras, accepts the rental agreement, enters their details and pays. There is no separate booking step.

- It is **on for a first installation and off on a site that already runs MHM Rentiva**, until you turn it on.
- The cart then holds one rental at a time.
- Rentals paid at pickup, transfers and carts with other products keep the two steps.

---

## 💰 Deposit System

MHM Rentiva features an advanced deposit (upfront payment) logic.
- **Setup:** Set the deposit per vehicle, or site-wide in MHM Rentiva > Settings > Payment tab: **Rental Payment Type** (*Full Payment Required*, *Deposit (Percentage)* or [*Pay at pickup*](#pay-at-pickup)) and **Deposit Rate (%)**. A vehicle with its own deposit rate uses that rate instead. The default site-wide deposit is 10%.
- **How it Works:** If the total vehicle rental cost is 1000 and the deposit is set to 20%, only 200 is reflected in the WooCommerce cart. The remaining 800 appears as **Due at pickup**, or as **Online by 24 December 2026 10:00** when the remaining amount is paid online (see below).
- **The two parts always add up.** The remaining amount is the total minus the deposit, so a deposit booking never costs a cent more than its total.

:::tip Developer Note
The `DepositCalculator::calculate_deposit()` class is used for deposit calculations. This class also accounts for add-ons and taxes.
:::

---

## ⏰ Remaining Payment: At Pickup or Online {#remaining-payment}

For a deposit booking, **Remaining payment** decides how the rest is collected. Set it at **MHM Rentiva > Settings > Booking Management**, in **Time Management Settings**.

| Option | What happens |
| :--- | :--- |
| **At pickup** (default) | The customer pays the remaining amount when the vehicle is handed over. This is how MHM Rentiva has always worked. |
| **Online, by the end of the free cancellation period** | The customer pays the remaining amount through your site, by a payment link, before free cancellation ends. If it is not paid by then, the booking is cancelled and the deposit is not refunded. |

The free cancellation period is **Cancellation Deadline (Hours)** in the same section. The payment deadline is that many hours before pickup.

When you save the setting as **Online**, a notice lists what it changes: you can no longer mark a remaining amount as paid in cash for your own vehicles (it is paid through a payment link), manual bookings on these vehicles are created in full with a payment link instead of an offline payment, and the deposit option is not offered when pickup is less than the cancellation period plus 24 hours away.

:::info Existing bookings do not change
A booking records its remaining-payment terms when it is made: the policy, the free cancellation hours and the deadline. Changing the setting later does not touch bookings that already exist. Bookings made before 6.5.0 are paid at pickup, as before. No database step runs on update.
:::

### What the customer sees

- **Vehicle page:** the deposit line says "Paid when booking; the rest online before the free cancellation period ends."
- **Cart and payment page:** the row that used to read **Due at pickup** reads, for example, **Online by 24 December 2026 10:00**, with a sentence under it: "If the remainder is not paid by 24 December 2026 10:00, the booking is cancelled and the deposit is not refunded." The booking summary, the bank transfer card and the confirmation e-mail use the same wording.
- **My Account:** the booking shows when to pay by and a **Pay Remaining Amount** button. It opens a WooCommerce order for the outstanding amount, paid with any payment method active on your site.
- **E-mail:** a reminder with the amount and the payment link goes out 24 hours before the deadline.

A deposit is offered only when there is time to pay the rest: when pickup is closer than the free cancellation hours plus 24 hours, the customer pays the full amount.

![Vehicle page booking card with the remainder online](/img/docs/screens/booking-card-remaining-online.webp)

*Vehicle page: the booking card with the deposit and "Online by …" for the remainder*

![Checkout with the remainder online](/img/docs/screens/checkout-remaining-online.webp)

*Checkout: the booking summary with the deposit, the remainder and its deadline*

![My Account booking detail with Pay Remaining Amount](/img/docs/screens/account-booking-remaining.webp)

*My Account > booking detail: progress, the remainder deadline and "Pay Remaining Amount"*

### What you can do as the administrator

On the booking's edit screen, in the **Payment Management** box:

- **Send Payment Link** e-mails the customer the link for the remaining amount, at any time.
- **Cancel without refund** appears once the customer's time has run out and the remaining amount is still unpaid. Enter the reason (it is required and goes to the booking history) and confirm. The customer is not refunded and receives the same e-mail as for the automatic cancellation.
- **Mark Payment Received**, **Process Remaining Amount** and the customer's receipt upload are not offered on these bookings, because every payment goes through a WooCommerce order. Approving a bank transfer receipt is not offered either.

MHM Rentiva also shows notices on its booking list and dashboard for the cases that need you: an unpaid debt after the vehicle was handed over, a hold that ran out unpaid, a payment that arrived after the cancellation, a bank transfer still waiting after the deadline, and a hand-entered booking nobody has paid. Each links to the matching bookings.

### What happens at the deadline

- A booking that still owes the remaining amount is **cancelled without a refund**, and only before pickup. What the customer paid is kept, and the customer receives the cancellation e-mail.
- **A bank transfer on hold postpones the cancellation.** An order waiting in WooCommerce as **On hold** (a transfer you have not yet confirmed) is not cancelled for you: confirm the transfer or use **Cancel without refund**. An order that is only **Pending** does not postpone it.
- A booking is **not cancelled by the system** when it was changed without the customer asking (you moved the pickup, re-priced it, or reopened it after a cancellation). The customer is e-mailed and has at least 24 hours to pay or to cancel free of charge. After that the decision is yours.
- A booking whose payments cannot be told apart (an order that also holds other items, payments in more than one currency, or records that do not agree) is held for you instead of being cancelled, and no refund is made automatically. Settle it in WooCommerce.
- **A payment that arrives after the cancellation is not applied** and does not reopen the booking. You see a warning on the booking with **Refund this payment** and **Reopen the booking**, and the customer is e-mailed that the payment is being reviewed.

### Paid on its own

A booking whose remaining amount is paid online is paid alone:

- It cannot be added to a cart that holds other items, and nothing else can be added next to it. The customer sees "This booking is paid on its own. Complete or remove the other items in your cart first, then add this booking again."
- **Coupons cannot be used** with it for now: "Coupons cannot be used with a booking whose remainder is paid online by a deadline."

### E-mails

Four customer e-mails belong to this flow. Each has its own **Enabled** switch under **MHM Rentiva > Settings > Notification Templates** (their text is not edited there): **Remaining Payment Reminder (Customer)**, **Cancelled: Remaining Payment Not Received (Customer)**, **Booking Changed: Remaining Payment (Customer)** and **Payment Received After Cancellation (Customer)**. The payment link e-mail, **Remaining Payment Link (Customer)**, is sent when you press **Send Payment Link**. See [Notification Templates](./notification-templates.md).

:::info MHM Rentiva Pro
With MHM Rentiva Pro 6.7.0, a vendor's vehicle always collects the remaining amount online, whatever this setting says. See the vendor pages for what vendors and their customers see.
:::

---

## 🤝 Pay at Pickup: No Payment on the Site {#pay-at-pickup}

Since 6.9.0. If you take the whole amount when you hand over the vehicle, choose **Pay at pickup**. The site then asks for no card, bank transfer or deposit. The visitor sends a **rental request**, you approve or reject it, and the booking is final once you approve it. The setting is off by default.

:::warning Before you turn it on
- **MHM Rentiva Pro users: update Pro to its latest version first**, then turn this on. An older Pro version counts requests nobody has paid as revenue.
- Look at the revenue in **MHM Rentiva's own reports**. WooCommerce Analytics also counts requests that are not paid yet.
:::

### Turn it on

1. Go to **MHM Rentiva > Settings > Payment tab** and set **Rental Payment Type** to **Pay at pickup**.
2. Set **Time to approve a request (hours)**: 24 by default, from 1 to 720. A request you do not approve in this time is cancelled, the vehicle can be rented again and the customer gets an e-mail. If the pickup is sooner, the time ends at the pickup.
3. Save. If the screen says that your checkout page is missing, press **Create the checkout page**. If it says that the page is not published, open it with **Edit the page** and publish it. Without this page visitors cannot send a request.

A second warning appears when some of the three customer e-mails of a request are switched off, because customers then would not hear from you.

![Pay at pickup in the payment settings](/img/docs/screens/pickup-settings-en.webp)

*Settings > Payment tab with "Pay at pickup"*

While it is on, the deposit rates of single vehicles, the **Remaining payment** setting and the **Prepayment notice** are not used for your own vehicles. Nothing is deleted: they work again when you choose another payment type.

### Where it applies

It applies to rentals of **your own vehicles**. These are paid as before, whatever you choose here:

- vehicles of vendors (Pro),
- transfers,
- other products of your shop.

They cannot share a cart with a rental request. The customer is told to send or remove the request first.

### What the visitor sees

- **Checkout page:** the vehicle, the dates and the price, the customer's details, and the box **Payment at pickup** instead of the payment methods. **Due now** is 0 and the whole amount is **Due at pickup**. The button reads **Send rental request**.
- **Thank-you page:** "We have received your request", with the request number, the dates and the time by which you answer.
- **My Account:** the booking is **Pending**, with **Due at pickup** under the amount. There is no pay button.
- **Several vehicles** can be asked for in one request. Each one is its own booking: you approve, reject and mark the payment of each one separately.

![Checkout of a rental request](/img/docs/screens/pickup-checkout-en.webp)

*Checkout page: the request is sent without a payment*

### Answer a request

A request waits in the booking list as **Pending**, with the last time to answer under its status. Use **Approve** or **Reject** in the row, or **Approve request** and **Reject request** in the **Payment Management** box of the booking.

- **Approve** confirms the booking. If the dates were taken meanwhile, it is refused with the reason: move the booking to other dates or another vehicle first.
- **Reject** cancels the booking. The vehicle can be rented again.
- **No answer in time:** the request is cancelled by itself. This also works while **Enable Auto Cancel** is off.

The customer gets one e-mail for each of these. The texts are under [Notification Templates](./notification-templates.md).

![Payment Management box of a request](/img/docs/screens/pickup-box-en.webp)

*Booking edit screen: the request waits for your answer*

### Mark the payment

Take the amount when you hand over the vehicle, then press **Mark Payment Received** in the **Payment Management** box. From then on the booking counts as revenue.

- An approved booking is **not cancelled because it is unpaid**. Once the pickup time has passed, the list and the box say **Payment not marked** until you mark it.
- **Marked by mistake?** Press **Take the payment mark back**. The status of the booking does not change and it leaves the revenue. This is possible while no refund is recorded.
- The price of a paid booking cannot be changed. Take the mark back first.
- **A refund is given by hand.** You record it on the booking; no money moves by itself, because the site never took any.

### Protection against fake requests

A request costs nothing to send and holds the vehicle until you answer, so there is a limit on requests nobody has answered:

- 5 for the same e-mail address or account, 10 for the same internet address,
- 10 vehicles in one request.

Requests that ran out without an answer in the last 7 days count too. If requests were refused because of the limit in the last 7 days, their number is shown under the setting.

This slows misuse down; it is no complete protection. For more, turn off guest checkout in **WooCommerce > Settings > Accounts & Privacy**.

:::note Sites behind a proxy or CDN
If your site is behind a proxy such as Cloudflare, all visitors may appear to come from the proxy's address. A hotel or office network also shares one address. Developers can name the trusted proxy headers with the `mhmrentiva_trusted_proxy_ip_headers` filter and change the limits with `mhmrentiva_pickup_request_limits`; 0 switches a limit off.
:::

### Before you go back to an older version

MHM Rentiva 6.8.x does not know requests: it would count them as revenue and could cancel the ones that are not paid. Before you go back, choose another payment type, save, answer the waiting requests and mark the payments you have received.

---

## 🧾 Prepayment Notice at Checkout

Since 6.6.0, you can show the customer the amount they agree to prepay before they place the booking. It is off by default; turn it on, and choose text or a tick box, under **Prepayment notice** in [Booking Settings](./booking-settings.md#-prepayment-notice).

- The notice sits above the button that confirms the booking at checkout, and on the payment page of a booking that is paid later. The amount is what is due now: the deposit for a deposit booking, otherwise the full price.
- It is not shown when the customer pays the remaining amount.
- With **The customer ticks a box**, a booking cannot be placed until the box is ticked.
- Each showing is saved with the booking and appears in its **Documents** box (see [Rental Documents](../03-features-usage/rental-documents.md)). If your theme removes the notice from the page, the record reads "not verified".
- The checkout stays on the classic page when a rental is in the cart, so the notice appears there. A payment sent straight to the WooCommerce Store API, without the page, has to confirm the prepayment in the request when the box mode is on.

---

## 🔎 Cancelled Paid Orders and Refund Review

When you cancel a paid order in WooCommerce, the booking is cancelled with it, and if the order still holds money that can be refunded, the booking is put up for **refund review**. Since 6.6.0.

- You receive one e-mail, the order gets a note, and the booking history records it. The review is the same one described under **Needs review** on [Bookings](../03-features-usage/bookings.md#cancellation-and-refund): refund the order (in a shared order, only the line of this booking), or close the review with **No refund is due** and a reason.
- A review you already closed with "No refund is due" is not reopened; the order gets a note and the log gets a line instead.
- If the order is reopened while the review is open, the review stays open.
- **Hourly check.** Once an hour the plugin looks for cancelled orders that still hold paid money, including orders cancelled before this version. It never changes a booking's status. After updating to 6.6.0, the first checks also go through older cancelled orders, so you may receive one review e-mail for each of them.
- **Notice.** While bookings wait, the booking list and the dashboard show a lasting notice, for example "1 booking is waiting for a refund review: it holds paid money that needs your decision", with a link to the filtered list.

### One order with several bookings or products

Since 6.10.0, cancelling one booking of such an order **refunds only its own share**, through the payment method of the order. The other bookings and products are not touched. When the share cannot be worked out for certain, nothing is refunded by itself: the booking waits in **Needs review**, and its **Refund** box names what to do. The steps are on [Bookings](../03-features-usage/bookings.md#shared-orders).

### A refund that was sent but is missing on the order {#refund-without-record}

It can happen that the payment method sends a refund, but WooCommerce cannot save it on the order. Since 6.10.0, the **Refund** box of the booking then says **The refund was sent, but the order has no record of it**, and MHM Rentiva starts no further refund on that order.

**Do not refund it again.** Check the refund with your payment method, then record it by hand on the WooCommerce order.

---

## ⏱️ Payment Deadline and Payment Method

- **The payment deadline is counted from the booking time** and is stored with the booking. Automatic cancellation reads that stored time. A customer whose card fails and who then switches to bank transfer gets a longer deadline, never a shorter one. Bank transfers use **Bank transfer payment window (minutes)** when you set it (see [Booking Settings](./booking-settings.md)).
- **A bank transfer never waits longer than the pickup** (since 6.10.0). When the pickup comes sooner than the payment window, the time ends at the pickup.
- **The real payment method is shown.** The **Payment Management** box and the booking list show the payment method of the WooCommerce order, for example the title of your bank transfer gateway, instead of a generic "Online".
- **The WooCommerce order screen** no longer lists MHM Rentiva's internal keys among the custom fields; a **Booking: #N** link takes you to the booking.

:::note Updating from an earlier version
Bookings opened before the update may be cancelled a few minutes earlier than expected once, because the deadline is now counted from the booking time.
:::

---

## 🔄 Price Changes and Retried Payments {#price-changes-and-retries}

Since 6.7.0:

- **An open cart follows the current price.** If you change the [pricing calendar](../03-features-usage/pricing-calendar.md) while a rental waits in a cart, the cart moves to the new price. If the total changed, or a deposit is no longer possible, the order is refused once with "The price of your rental changed. Please check the new total.", and the customer sees the new total before paying. A vehicle whose price cannot be calculated is named.
- **Rental day limits apply in the cart and at checkout too.** If you raise the minimum after a rental was added, its line is removed from the cart with a message. A paid order is never refused, and transfers are exempt.
- **After a declined payment** the customer can try again with the same deposit, or switch between **Deposit** and **Full Payment**. The new order gets its own booking. The unpaid first booking is cancelled, its history notes the number of the new order, and the customer gets no cancellation e-mail.
- **A deposit is no longer taken** when less than an hour is left before the date the remaining amount is due, also on the order's payment page. The customer then pays the full amount.
- **The order button waits** after the customer switches between deposit and full payment, until the new total is on the page. In a cart with other products **Deposit** stays selected.
- **A rental paid in full** is recorded without a leftover deposit, on the booking screen and in the rental agreement.
- **When an order fails or goes on hold,** a rental under way keeps its status, a cancelled booking stays cancelled and a payment you recorded by hand is kept. The order gets a note.

---

## 🔁 Payment Details Worth Knowing

- **A declined card does not cancel the booking.** The booking waits for payment and the customer can pay again with WooCommerce's **Pay** link. It is cancelled automatically only if no payment arrives within the **Payment Deadline (Minutes)** (see [Booking Settings](./booking-settings.md)).
- **A transfer booked too late for a deposit** (Pro): when the vehicle's remaining amount is paid online, a transfer whose start is closer than the free cancellation hours plus 24 hours is paid in full, like a rental. This includes a vendor's vehicle, which always collects the remaining amount online.
- **Moving a booking to another vehicle** while its deposit payment is still in progress (for example a bank transfer on hold) keeps the booking's payment terms, and the remaining amount is not lost. A move between your own vehicles and vendor vehicles waits until the payment completes or its order is cancelled.
- **A remaining-payment order clears the balance only with new money.** A payment through the booking's current link, for the full amount due, closes the balance. A link that is out of date, or an order that is paid again after an earlier payment, leaves the balance as it is and puts a warning on the booking until you click **I have checked it**.
- **Stores that enter prices without tax:** when a booking is re-priced after its deposit was paid, the remaining amount takes the deposit's tax into account, and refunds are counted without their tax when MHM Rentiva works out how much money it kept.
- **A transfer in the cart** shows its route and pickup time, and no return date.
- **A cancelled or refunded rental's thank-you page** no longer says the booking was received and no longer shows bank details to pay for it.

---

## 🛠️ Supported Payment Methods

All WooCommerce-compatible plugins work with MHM Rentiva. The most commonly used:
- **Global:** Stripe, PayPal, Square.
- **Local (Turkey):** iyzico, PayTR, Param.

---

![Settings > Payment Settings tab](/img/docs/screens/settings-payment.webp)

*MHM Rentiva > Settings > Payment tab — deposit and other settings screen*

---

---

### Section Summary
- **WooCommerce is required** for frontend payments.
- Rentals use the classic cart and payment pages; **cash on delivery** is not offered for rentals.
- The **Deposit** feature lets you collect upfront payments.
- **Offline** payment support is available for manually created bookings.
- **Pay at pickup** takes rental requests without a payment on the site.
- The **Remaining payment** setting lets you collect the rest of a deposit online, before free cancellation ends.

### Changelog
| Date | Version | Note |
| :--- | :--- | :--- |
| 02.01.2027 | 6.10.0 | One-page booking; a cancelled booking refunds its own share of a shared order; refunds without a record; bank details in the e-mail and My Account; transfer time ends at the pickup. |
| 29.12.2026 | 6.9.0 | **Pay at pickup**: rental requests without a payment on the site. |
| 27.12.2026 | 6.8.0 | Several bookings or products in one order: cancelling one never refunds the order; refund the line of the booking. |
| 23.12.2026 | 6.7.0 | Price changes in an open cart, rental day limits at checkout, retrying a declined payment, late deposits, and failed or on-hold orders. |
| 14.12.2026 | 6.6.0 | Prepayment notice, refund review of cancelled paid orders, hourly check and notice, payment deadline counted from the booking time, real payment method and cleaner WooCommerce order screen. |
| 03.12.2026 | 6.5.2 | Time to pay by on the bank transfer card and in the booking e-mail; receipt size limit. |
| 02.12.2026 | 6.5.1 | Payment options of a mixed cart use the deposit card's accent colour. |
| 01.12.2026 | 6.5.0 | Remaining payment setting (At pickup or Online), what happens at the deadline, paid-alone rule, declined card, vehicle move and tax notes added. |
| 18.11.2026 | 6.4.0 | Classic cart page setting, payment page labels, cash on delivery rule, guest account offer and bank transfer card added. |
| 23.04.2026 | 4.27.2 | English translation added. |
| 18.03.2026 | 4.21.2 | Content updated to hybrid model. |
| 26.02.2026 | 4.21.0 | Initial version created. |
