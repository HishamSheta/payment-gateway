<p align="center">
  <img src="docs/banner.svg" alt="A Vodafone Cash payment confirmed and the order marked paid" width="100%">
</p>

<p align="center">
  <img alt="Next.js" src="https://img.shields.io/badge/Next.js-16-000000?style=flat-square&logo=nextdotjs&logoColor=white">
  <img alt="Supabase" src="https://img.shields.io/badge/Supabase-Postgres%20%2B%20Realtime-3ECF8E?style=flat-square&logo=supabase&logoColor=white">
  <img alt="Kotlin" src="https://img.shields.io/badge/Kotlin-Android%20app-7F52FF?style=flat-square&logo=kotlin&logoColor=white">
  <img alt="Vercel" src="https://img.shields.io/badge/Vercel-deployed-000000?style=flat-square&logo=vercel&logoColor=white">
  <img alt="Live" src="https://img.shields.io/badge/in%20production-6%2B%20months-2E7D32?style=flat-square">
</p>

<p align="center"><b>English</b> · <a href="README.ar.md">العربية</a></p>

<p align="center"><a href="#-highlights">Highlights</a> · <a href="#-features">Features</a> · <a href="#-how-it-works">How it works</a> · <a href="#-built-with">Built with</a></p>

---

Most small online sellers in Egypt are paid by **Vodafone Cash** or **InstaPay** transfer. Then someone has to watch the phone, match each transfer to an order by hand, and send the product over WhatsApp.

This gateway does all of that automatically. The customer transfers the amount shown on the payment page, an app on the seller's phone recognizes the payment, and within seconds the customer's page turns to **"Paid"** with a download link. No one has to check anything.

Live for more than six months on [nizam-altayibat.store](https://nizam-altayibat.store), where it has completed dozens of orders without a single manual check.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/visuals/stats-en-dark.svg">
    <img src="docs/visuals/stats-en-light.svg" alt="Key numbers" width="100%">
  </picture>
</p>

<p align="center"><a href="https://nizam-altayibat.store"><picture><source media="(prefers-color-scheme: dark)" srcset="docs/visuals/visit-en-dark.svg"><img src="docs/visuals/visit-en-light.svg" alt="nizam-altayibat.store" width="520"></picture></a></p>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/visuals/journey-en-dark.svg">
    <img src="docs/visuals/journey-en-light.svg" alt="From transfer to delivery" width="100%">
  </picture>
</p>

## <picture><source media="(prefers-color-scheme: dark)" srcset="docs/visuals/icons/target-dark.svg"><img src="docs/visuals/icons/target-light.svg" width="22" height="22" alt=""></picture> Highlights

<table>
<tr>
<td width="50%" valign="top">
<picture><source media="(prefers-color-scheme: dark)" srcset="docs/visuals/icons/n1-dark.svg"><img src="docs/visuals/icons/n1-light.svg" width="24" height="24" alt=""></picture><br>
<b>Confirmation without a human</b><br>
An app on the seller's phone confirms each payment and matches it to the right order automatically, in seconds.
</td>
<td width="50%" valign="top">
<picture><source media="(prefers-color-scheme: dark)" srcset="docs/visuals/icons/n2-dark.svg"><img src="docs/visuals/icons/n2-light.svg" width="24" height="24" alt=""></picture><br>
<b>Instant delivery</b><br>
The customer gets the file the moment the payment arrives, at any hour.
</td>
</tr>
<tr>
<td width="50%" valign="top">
<picture><source media="(prefers-color-scheme: dark)" srcset="docs/visuals/icons/n3-dark.svg"><img src="docs/visuals/icons/n3-light.svg" width="24" height="24" alt=""></picture><br>
<b>Works with what customers already use</b><br>
Vodafone Cash and InstaPay, no cards or bank accounts.
</td>
<td width="50%" valign="top">
<picture><source media="(prefers-color-scheme: dark)" srcset="docs/visuals/icons/n4-dark.svg"><img src="docs/visuals/icons/n4-light.svg" width="24" height="24" alt=""></picture><br>
<b>One line of code</b><br>
Any website can add the payment box with a single script tag.
</td>
</tr>
<tr>
<td width="50%" valign="top">
<picture><source media="(prefers-color-scheme: dark)" srcset="docs/visuals/icons/n5-dark.svg"><img src="docs/visuals/icons/n5-light.svg" width="24" height="24" alt=""></picture><br>
<b>Safe</b><br>
Every payment is verified before it counts, a transfer can't pay twice, and downloads are private.
</td>
</tr>
</table>

## <picture><source media="(prefers-color-scheme: dark)" srcset="docs/visuals/icons/grid-dark.svg"><img src="docs/visuals/icons/grid-light.svg" width="22" height="22" alt=""></picture> Features

<table>
<tr><td width="20%"><a href="#for-the-customer">For the customer</a></td><td width="20%"><a href="#for-the-seller">For the seller</a></td><td width="20%"><a href="#the-phone-app-android">The phone app (Android)</a></td><td width="20%"><a href="#for-developers">For developers</a></td><td width="20%"><a href="#security">Security</a></td></tr>
</table>


### For the customer

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/visuals/checkout-en-dark.svg">
    <img src="docs/visuals/checkout-en-light.svg" alt="Checkout page before and after payment" width="100%">
  </picture>
</p>


- **Clear payment page:** the exact amount, the number or InstaPay link to pay to, and a copy button for each.
- **Choose the method:** Vodafone Cash or InstaPay tabs, each with its own steps.
- **Countdown:** the order is reserved for 15 minutes, with a timer that warns in the last minute.
- **Updates by itself:** the page changes to "Paid" as soon as the payment arrives, without refreshing.
- **Instant download** through a private link that works once and expires.
- Arabic interface, works on any phone.

<p align="center"><img src="docs/visuals/screens/checkout-widget.png" alt="The live checkout page (transfer number hidden)" width="360"></p>

### For the seller

- **No more checking the phone:** payments are matched to orders automatically.
- **Products and prices** kept in one place, with each product's file or content.
- **Full record of every payment**, linked to its order.
- **No double counting:** the same transfer can never pay two orders.
- **Keeps up with wallet updates** without an app update.

### The phone app (Android)

- **Recognizes the payments** that reach the seller by Vodafone Cash and InstaPay.
- **Never loses a payment:** if the internet is down, the payment is saved and sent when it's back.
- Runs in the background and **starts again after the phone restarts**.
- Simple setup screen, with the settings stored encrypted on the phone.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/visuals/offline-en-dark.svg">
    <img src="docs/visuals/offline-en-light.svg" alt="A payment is never lost when the internet drops" width="100%">
  </picture>
</p>

### For developers

- **Add it to any site** with a single line, no changes to the site's own code.
- A callback when the payment succeeds, a loading state and a retry button.
- A small REST API for orders, payments and delivery.

### Security

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/visuals/security-en-dark.svg">
    <img src="docs/visuals/security-en-light.svg" alt="Security" width="100%">
  </picture>
</p>


- **Only genuine payments count:** every payment from the seller's phone is verified before it pays an order, so a fake or repeated payment is refused.
- Every input is validated.
- **Private downloads:** each customer gets a private link that works once.
- Orders and payments are protected at every level, and secrets stay on the server.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/visuals/status-en-dark.svg">
    <img src="docs/visuals/status-en-light.svg" alt="The checkout page states" width="100%">
  </picture>
</p>

## <picture><source media="(prefers-color-scheme: dark)" srcset="docs/visuals/icons/flow-dark.svg"><img src="docs/visuals/icons/flow-light.svg" width="22" height="22" alt=""></picture> How it works

```mermaid
sequenceDiagram
    participant C as Customer
    participant W as Store page
    participant S as Gateway server
    participant P as Seller's phone
    C->>W: Buy
    W->>S: Create order
    S-->>W: Payment details
    C->>P: Vodafone Cash or InstaPay transfer
    P->>S: Payment received (verified)
    S->>S: Match payment to order, mark paid
    S-->>W: Live update
    W-->>C: Paid. Download now
```

## <picture><source media="(prefers-color-scheme: dark)" srcset="docs/visuals/icons/layers-dark.svg"><img src="docs/visuals/icons/layers-light.svg" width="22" height="22" alt=""></picture> Built with

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://skillicons.dev/icons?i=nextjs,react,supabase,postgres,kotlin,androidstudio,vercel&theme=dark">
    <img src="https://skillicons.dev/icons?i=nextjs,react,supabase,postgres,kotlin,androidstudio,vercel&theme=light" alt="nextjs, react, supabase, postgres, kotlin, androidstudio, vercel" height="48">
  </picture>
</p>


| Part | Technology |
|---|---|
| Server and pages | Next.js 16, React 19 |
| Data and live updates | Supabase (PostgreSQL, Realtime) |
| Validation | Zod |
| Android app | Kotlin, Jetpack Compose, Room, WorkManager |
| Hosting | Vercel |

---

<p align="center"><sub>Designed and built by <a href="https://github.com/HishamSheta">Hisham Sheta</a> · June 2026 · <a href="LICENSE">All rights reserved</a></sub></p>
