<p align="center"><img src="docs/logo.svg" width="320" alt="Keypost"></p>

<p align="center"><b>Self-hosted license keys and file delivery on top of Stripe.</b></p>
<p align="center">Same API as Lemon Squeezy Digital Fulfillment: change one base URL and your existing clients keep working. Import every historical order, license key and file in one go.</p>

<p align="center">
  <a href="#quick-start">Quick start</a> ·
  <a href="#migrate-from-lemon-squeezy">Migrate from Lemon Squeezy</a> ·
  <a href="#connect-stripe-in-5-steps">Connect Stripe</a> ·
  <a href="docs/API_COMPATIBILITY.md">API compatibility</a> ·
  <a href="docs/ARCHITECTURE.md">Architecture</a>
</p>

<p align="center">
  <a href="https://github.com/GanymedeNil/Keypost/actions/workflows/ci.yml"><img alt="CI" src="https://github.com/GanymedeNil/Keypost/actions/workflows/ci.yml/badge.svg?branch=main"></a>
  <img alt="Go" src="https://img.shields.io/badge/Go-API-00ADD8?logo=go&logoColor=white">
  <img alt="Next.js" src="https://img.shields.io/badge/Next.js-16-000000?logo=nextdotjs&logoColor=white">
  <img alt="shadcn/ui" src="https://img.shields.io/badge/shadcn%2Fui-neutral-000000">
  <img alt="PostgreSQL" src="https://img.shields.io/badge/PostgreSQL-18-336791?logo=postgresql&logoColor=white">
  <img alt="Stripe" src="https://img.shields.io/badge/Stripe-powered-635BFF?logo=stripe&logoColor=white">
  <a href="LICENSE"><img alt="License: MIT" src="https://img.shields.io/badge/License-MIT-green"></a>
</p>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/screenshots/dashboard-dark.webp">
  <img alt="Keypost back office: dashboard" src="docs/screenshots/dashboard.webp" width="100%">
</picture>

> [!WARNING]
> **Keypost sits in the payment path: it creates orders, refunds, subscriptions and license entitlements, and it comes with no warranty.** Anyone who deploys it must test it thoroughly in their own business scenario before taking real money, and is solely responsible for the outcome. The authors accept no liability for any loss, including financial loss. See the [Disclaimer](#disclaimer).

## Why Keypost

Lemon Squeezy stops processing transactions on **March 31, 2027**. Its official advice is to move to Stripe Managed Payments, but that only collects payments:
**it does not deliver license keys, files or download links, and your historical orders, keys and files are not migrated.** Keypost fills in that layer.

| What you use on Lemon Squeezy | Stripe alone | With Keypost |
| --- | :---: | --- |
| License keys and the activate / validate / deactivate API | ❌ | ✅ Requests, responses, error messages and rate limits match LS; clients only change the base URL |
| Orders, subscriptions, customers, JSON:API | Partial | ✅ `/v1/*` has the same shapes as LS; the official SDKs work through a custom base URL |
| Outgoing webhooks (16 events such as `order_created`) | ❌ | ✅ Same event names, same payloads, same signature (HMAC-SHA256); your verification code stays as is |
| File delivery and download links | ❌ | ✅ Signed links, expiry, per-file per-IP download limits |
| Customer self-service (My Orders) | ❌ | ✅ Magic-link sign-in, license keys, downloads, Stripe billing portal |
| Historical orders, keys, instances, files | ❌ | ✅ One-click import that **keeps the original IDs, key strings, instance UUIDs and the files themselves** |

> **Checked against a real account.** The License API and the JSON:API were compared field by field and scenario by scenario with a real Lemon Squeezy test-mode account (activate, over the limit, validate, deactivate, expire… identical responses).
> On the Stripe side, payment, delivery, refund and subscription cancellation were run end to end in a sandbox. Resources without a real sample (subscriptions, subscription invoices, files) follow the official docs. See [API compatibility](docs/API_COMPATIBILITY.md).

## Features

<table>
<tr>
<td width="33%" valign="top"><b>Drop-in compatibility layer</b><br>The License API, JSON:API and outgoing webhooks match Lemon Squeezy, including error messages and event order. Replace <code>api.lemonsqueezy.com</code> with your own domain and you are done.</td>
<td width="33%" valign="top"><b>Stripe fulfillment</b><br>Verified, idempotent handling of Checkout, renewals, failures, cancellations and refunds. Orders, subscriptions and license keys are created automatically and receipt e-mails go out.</td>
<td width="33%" valign="top"><b>Complete data migration</b><br>Import from the LS API or an offline archive. Dry run, ID-conflict guard, LS-to-Stripe customer mapping, auto-match and a mapping report.</td>
</tr>
<tr>
<td valign="top"><b>Back office</b><br>Orders (refund, resend receipt, export), customers, subscriptions, license keys, products and files, webhook delivery log, Stripe event replay, API keys, members and an audit log. English and Chinese, light and dark themes.</td>
<td valign="top"><b>Secure by default</b><br>Two-factor authentication (TOTP) is mandatory for ever