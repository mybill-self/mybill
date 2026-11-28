<div align="center">

<a href="https://mybill.com.bd">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://mybill.com.bd/brand/mybill-logo-white.png">
    <img src="https://mybill.com.bd/brand/mybill-logo-dark.png" alt="MyBill" height="72">
  </picture>
</a>

## The WHMCS alternative for hosting companies

Self-hosted billing and automation: invoices, payments, domains, server provisioning and support in one panel you install on your own server.

[Website](https://mybill.com.bd) · [Pricing](https://mybill.com.bd/pricing) · [Documentation](https://mybill.com.bd/docs) · [API reference](https://mybill.com.bd/api-reference) · [Integrations](https://mybill.com.bd/integrations) · [Changelog](https://mybill.com.bd/changelog) · [Contact](https://mybill.com.bd/contact)

<img src="https://mybill.com.bd/screens/dashboard.webp" alt="MyBill admin dashboard" width="100%">

</div>

## Overview

MyBill is billing and automation software built for web hosting businesses. It takes every order from checkout to a live service:

1. A customer orders a hosting plan and a domain from your branded order form.
2. MyBill raises the invoice and marks it paid when your gateway confirms the payment.
3. The server module creates the hosting account, the registrar module registers the domain, and the welcome email is sent.
4. Renewal invoices, reminders, late fees and overdue suspensions then run on schedule.

MyBill is self-hosted: it runs on your own server, and client records, invoices and payment logs stay in your database.

## Why hosting companies choose MyBill as a WHMCS alternative

- **Pay monthly or once.** Lifetime licenses are available, so there is no recurring fee if you prefer to own your license outright.
- **Unlimited clients on every plan.** Pricing is based on the number of brands you run, not on how many clients you have.
- **Local payments built in.** bKash, SSLCommerz, shurjoPay, aamarPay, EPS and PayStation work out of the box, alongside Stripe and PayPal.
- **BDT and USD pricing.** Price products in Taka and Dollars and bill each client in their own currency.
- **Easy migration from WHMCS.** The built-in importer brings clients, products, services, domains and invoices across.
- **Familiar, action-based API.** One endpoint with named actions, so existing integrations are straightforward to move over.
- **Modern admin and client area.** A fast, clean interface for your team and a self-service portal for your customers.

> This repository contains product documentation only. MyBill is commercial software, licensed per installation. See [Licensing](#licensing).

## Features

| Area | Highlights |
| --- | --- |
| Billing and invoicing | Recurring and one-off invoices, monthly to triennial cycles, pro-rata upgrades, credit, refunds, taxes and branded PDF invoices |
| Payment gateways | bKash, SSLCommerz, shurjoPay, aamarPay, EPS, PayStation, Stripe, PayPal and manual bank transfer, reconciled automatically |
| Auto-provisioning | Create, suspend, unsuspend and terminate accounts on your servers, with server groups and load-based filling |
| Domains | Live TLD availability checker, registration, transfers, renewals, nameservers, locks and EPP codes |
| Products | Hosting, VPS, licenses and add-ons with configurable options, custom fields and per-cycle pricing in BDT and USD |
| Clients | Client profiles, contacts, sub-users with permissions, client groups, notes and activity history |
| Client area | Self-service portal for ordering, paying, managing services and domains, and opening tickets |
| Multi-brand | Run several hosting brands from one installation, each with its own domain, logo and email design |
| Support | Ticket desk with departments, priorities, staff assignment and canned replies |
| Promotions | Percentage, fixed and free-setup coupons with limits, caps, expiry and recurring discounts |
| Reports | Income, sales, renewals and outstanding balances by period, product and gateway |
| API | One endpoint and over 120 actions for clients, orders, billing, services, domains and support |
| Migration | Built-in importer for clients, products, services, domains and invoices from WHMCS |

## Screenshots

| Invoices | Payment gateways |
| --- | --- |
| <img src="https://mybill.com.bd/screens/invoices.webp" alt="Invoices" width="100%"> | <img src="https://mybill.com.bd/screens/gateways.webp" alt="Payment gateways" width="100%"> |

| Domain registrations | Clients |
| --- | --- |
| <img src="https://mybill.com.bd/screens/domains.webp" alt="Domain registrations" width="100%"> | <img src="https://mybill.com.bd/screens/clients.webp" alt="Clients" width="100%"> |

### Client area

| Dashboard | Domain search |
| --- | --- |
| <img src="https://mybill.com.bd/screens/client-dashboard.webp" alt="Client area dashboard" width="100%"> | <img src="https://mybill.com.bd/screens/client-domains.webp" alt="Client area domain search" width="100%"> |

## Integrations

| Type | Supported |
| --- | --- |
| Control panels | cPanel/WHM, DirectAdmin, Plesk, Webuzo, aaPanel, NexPanel, Virtualizor, VirtFusion, Solus (SolusVM) |
| Domain registrars | ResellerClub, Namecheap, Dynadot, Spaceship, ConnectReseller, ResellBiz, ResellCube, Namely, GetBD, Liquid, SAV |
| Payment gateways | bKash, SSLCommerz, shurjoPay, aamarPay, EPS, PayStation, Stripe, PayPal |
| Cloud providers | Hetzner, Contabo, OVHcloud, BDIXVPS, Mailcheap |

Every integration is a module, so new servers, registrars and gateways can be added without changing the core. See the full list at [mybill.com.bd/integrations](https://mybill.com.bd/integrations).

## Installation

MyBill ships with a web installer, so no SSH or command line is needed:

1. Download the latest zip from My Software in the client area at [my.mybill.com.bd](https://my.mybill.com.bd).
2. Upload and extract it outside `public_html`, and point your billing domain's document root at the `public` folder.
3. Create an empty MySQL database and user.
4. Open `https://billing.yourcompany.com/install` and follow the steps: requirements, license, database, admin account and install.
5. Add the cron job the installer shows, then sign in at `/admin`.

The installer only accepts an empty database and deletes itself when it finishes.

| Component | Version |
| --- | --- |
| PHP | 8.3 or newer (8.4 recommended) |
| Database | MySQL 5.7+ or MariaDB 10.3+ |
| Hosting | cPanel hosting, VPS or dedicated server, with SSL |
| Scheduler | One cron job, every minute |

```bash
* * * * * cd /home/you/mybill && php artisan schedule:run >> /dev/null 2>&1
```

Full setup steps are in the [documentation](https://mybill.com.bd/docs). Release notes for every version are in the [changelog](https://mybill.com.bd/changelog).

## API

Every request is a `POST` to `/api` on your billing domain, with an action name and its parameters. Authenticate with an API credential created under Setup, API & Webhooks.

```bash
curl -X POST https://billing.yourhost.com/api \
  -H "Authorization: Bearer IDENTIFIER.SECRET" \
  -d action=GetClientsDetails \
  -d client_id=12
```

```json
{
  "result": "success",
  "client": { "id": 12, "first_name": "Rahim", "last_name": "Uddin", "status": "active" }
}
```

See the [API reference](https://mybill.com.bd/api-reference) for all action groups.

## Licensing

Every plan includes the full platform, unlimited clients and every module. Plans differ by the number of active brands.

| Plan | Brands | Monthly | Lifetime (one-time) |
| --- | --- | --- | --- |
| Starter | 2 | BDT 699 / USD 9.99 | BDT 5,999 / USD 99 |
| Standard | 5 | BDT 999 / USD 14.99 | BDT 9,999 / USD 149 |
| Professional | 10 | BDT 1,499 / USD 19.99 | BDT 14,999 / USD 199 |
| Enterprise | Unlimited | BDT 1,999 / USD 27.99 | BDT 24,999 / USD 279 |

Standard and above include instant support and multiple domain support. Updates are included while the license is active. Order at [mybill.com.bd/pricing](https://mybill.com.bd/pricing).

## Support

| Need | Where |
| --- | --- |
| Sales and licensing | [sales@mybill.com.bd](mailto:sales@mybill.com.bd) |
| Customer support | [my.mybill.com.bd](https://my.mybill.com.bd) |
| Setup guide | [mybill.com.bd/docs](https://mybill.com.bd/docs) |
| Common questions | [mybill.com.bd/faq](https://mybill.com.bd/faq) |

---

<div align="center">

Copyright MyBill. All rights reserved.

</div>
