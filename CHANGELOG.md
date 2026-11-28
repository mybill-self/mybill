# Changelog

All notable changes to MyBill, the self-hosted billing and automation platform and WHMCS alternative for hosting companies.

Customers install updates from Admin > Utilities > Update MyBill. Licensed customers can also download each release from My Software in the client area at [my.mybill.com.bd](https://my.mybill.com.bd).

## 1.0.29 (2026-11-28)

- License welcome email: new License Activated template with the license key, download link, install guide and a link to manage the license. License products use it automatically, and each product's chosen Welcome Email is now respected.
- Every email template now includes a client area login link, and new merge fields are available: company.login_url, services/invoices/domains URLs, service.url, domain.url and license.* fields.
- Invoice, ticket and service links in emails now open the right page in both client area layouts.
- License services show only the license details and download on their overview page.
- New public changelog API: GET /api/v1/changelog on the license server.

## 1.0.28 (2026-11-28)

- Installer works well on phones: compact step header with progress bar, no sideways scrolling, wrapped details and a Copy button for the cron line.
- License and update checks are limited per license instead of per server IP, so many sites on one shared server can update at the same time.

## 1.0.27 (2026-11-28)

- The web installer now uses the official MyBill logo and brand colours, and fits small phone screens.

## 1.0.26 (2026-11-28)

- New web installer: upload MyBill and open /install to check the server, activate the license, connect an empty database and create the admin account without SSH. It locks itself and deletes its own files when done, and never touches a database that already has data. The installation guide in My Software is updated.

## 1.0.25 (2026-11-28)

- Updates now come from the MyBill license server: each site asks with its license key and domain, gets a signed answer and a short-lived private download link. Sites without an active license no longer receive update packages.

## 1.0.24 (2026-11-28)

- Customers with an active MyBill license can now download the latest release from My Software (also linked on their license and in Help > Downloads), with release notes, SHA-256 checksum, download history and an installation guide. Download links are signed, expire after 10 minutes and are logged.

## 1.0.23 (2026-11-28)

- New Software Releases page (Services > Software Releases, with License Manager on): upload MyBill packages in parts, automatic safety and checksum checks, publish, roll back, archive and delete, plus download and failed license check logs.

## 1.0.22 (2026-11-28)

- Stronger license protection: only the official license server counts as the seller, local-address exemptions check the real site address, license checks now use a one-time code so old answers cannot be replayed, sites without a verified license cannot install updates or add extra brands, and suspicious license activity is reported to admins.

## 1.0.21 (2026-11-28)

- Orders with a 0.00 total (for example a price override of 0) now always create an invoice. The invoice is marked paid straight away, so the order and its services carry on as before.

## 1.0.20 (2026-11-28)

- Invoice number padding is limited to 12 digits, and a new Next Invoice Number setting lets you start invoices at a number like 10001.

## 1.0.19 (2026-11-28)

- Redesigned brand settings pages: grouped sections, layout and colour pickers, on/off switches, selectable catalog chips, gateway credential cards and a setup progress checklist.

## 1.0.18 (2026-11-28)

- Brand settings page uses the standard admin header and tabs.

## 1.0.17 (2026-11-28)

- Multiple Brands module: run separate branded billing portals, each on its own domain, from one MyBill. Per-brand interface, SEO, legal pages, sign-up rules, captcha and social login keys, email design and templates, nameservers, invoice and ticket numbering, catalog, payment gateways with own credentials, support departments and content. Admin brand switcher, staff limited to brands, brand comparison on the dashboard, brand filter on reports and exports, brand-limited API keys, move clients between brands. Cookie notice for the client area.

## 1.0.16 (2026-11-28)

- Updates keep the PHP version that cPanel sets in public/.htaccess, so a site never falls back to an older PHP after an update.

## 1.0.15 (2026-11-28)

- SAV and any new domain registrar or server module now show on every site, even when the site's settings list older modules.

## 1.0.14 (2026-11-28)

- Admin service page shows the MyBill license: key with show and copy, status, bound domain, plan features, last check and a Reissue button. Brand limits from your MyBill license.

## 1.0.13 (2026-11-28)

- Brand limits from your MyBill license: Starter 2, Standard 5, Professional 10, Enterprise unlimited. Setup > Brands shows how many active brands your license allows.

## 1.0.12 (2026-11-28)

- Updater: finishes or undoes an interrupted update by itself and turns maintenance mode off
- Updater: checks backups before installing, locks backup files, checks free disk space
- Admin stays open during updates; only the client area shows the update page
- License Manager module: sell and manage MyBill licenses; MyBill License page and daily license check
- Client area: service upgrade/downgrade, Statements & Receipts, new Add Funds with wallet auto-pay, transfer domains page
- Admin: dashboard cards drag with a mouse only (phones scroll), mobile search icon

## 1.0.11 (2026-11-27)

- Import: never store passwords that fail to decrypt

## 1.0.10 (2026-11-27)

- Gateways: mode label only on active gateways
- Domains: correct registrar detection, live nameservers, Refresh Nameservers

## 1.0.9 (2026-11-27)

- Domains: correct registrar detection (no manual EPP for API registrars), live nameservers and Refresh Nameservers

## 1.0.8 (2026-11-27)

- Merge several WHMCS into one MyBill without duplicates

## 1.0.7 (2026-11-27)

- WHMCS import: long values are trimmed to fit instead of failing
- Page titles use your company name
- Branded update page and shorter maintenance

## 1.0.6 (2026-11-27)

- Page titles and staff notifications use your company name
- Branded update page and much shorter maintenance during updates

## 1.0.5 (2026-11-27)

- Branded update page and much shorter maintenance during updates

## 1.0.4 (2026-11-27)

- WHMCS importer: live database or backup file (MySQL/MariaDB, .sql/.gz/.zip/cPanel .tar.gz)
- Live progress with time left, undo and comparison report
- Imported customers keep their WHMCS passwords

## 1.0.3 (2026-11-27)

- Breeze is now the default client area interface.

## 1.0.2 (2026-11-27)

- The MyBill logo and icon are now the default branding on every site.

## 1.0.1 (2026-11-27)

- First public release of MyBill.
- Client Contacts and Team management split in the admin client profile.
- Order form templates with selectable designs per product category.
- Redesigned Network Status page with 30-day uptime history.
