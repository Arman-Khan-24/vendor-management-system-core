<div align="center">
<a name="readme-top"></a>

![OrderLedger — From the first order to the final payment.](docs/assets/banner.svg)

<img src="frontend/public/ledger.svg" alt="OrderLedger logo" width="80">

# OrderLedger

**Turn everyday orders into clear accounts.**

A full-stack order, invoicing, and payment ledger for small wholesale businesses.<br/>
Capture orders, manage deliveries, and see what each customer owes in one workspace.

[**Live app**][demo-link] · [**Features**](#features) · [**Screenshots**](#the-platform) · [**Get started**](#setup) · [**Architecture**](#architecture) · [**Report an issue**][issues-link]

[![React 19][react-badge]](frontend/package.json)
[![TypeScript][typescript-badge]](frontend/src/)
[![Node.js 22 or later][node-badge]](backend/package.json)
[![PostgreSQL][postgres-badge]](backend/src/database/migrations/)
[![Verify OrderLedger][ci-badge]][ci-link]

</div>

<br/>

<div align="center">

![OrderLedger dashboard with outstanding balances, recent collections, and order activity](docs/images/dashboard.png)

<sub>Actual application, captured locally with synthetic business data. Displayed amounts are demonstration records.</sub>

</div>

<details>
<summary><strong>Explore the README</strong></summary>

- [Why OrderLedger](#why-orderledger)
- [Features](#features)
- [The platform](#the-platform)
- [Engineering highlights](#engineering-highlights)
- [Architecture](#architecture)
- [Technology stack](#technology-stack)
- [Setup](#setup)
- [Development and verification](#development-and-verification)
- [Documentation](#documentation)
- [Current boundaries](#current-boundaries)
- [FAQ](#faq)
- [Author](#author)

</details>

## Why OrderLedger

A wholesaler can receive an order in a message, deliver it on credit, and collect one payment against several bills days later. Keeping the order, invoice, and customer balance consistent is the work behind the sale.

OrderLedger connects that workflow. Businesses maintain their own catalog and customers, move orders from **Received** to **Packed** to **Delivered**, generate invoices, and record collections against unpaid bills. Text and photo import can turn a customer's list into an editable order draft; a WhatsApp integration adds customer confirmation before an order enters the ledger.

**One connected record from order entry to payment collection.**

Each business has its own records, branding, units, payment terms, and billing settings. Fresh produce, grocery, dairy, and custom presets provide starting configurations.

## Features

<table>
  <tr>
    <td width="50%" valign="top">
      <strong>Capture an order your way</strong><br/>
      Enter items manually or extract a draft from text or a JPEG/PNG photo using Gemini or Groq. Review products, units, and quantities before saving.
    </td>
    <td width="50%" valign="top">
      <strong>Keep deliveries and invoices together</strong><br/>
      Track received, packed, and delivered orders. Generate invoices at the configured stage, with saved product prices and billing details.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <strong>Know what each customer owes</strong><br/>
      Record partial or combined payments, allocate collections to unpaid invoices, and inspect customer statements, outstanding balances, and dues aging.
    </td>
    <td width="50%" valign="top">
      <strong>Make the workspace fit the business</strong><br/>
      Customize branding, catalog labels, units, categories, tax, and payment terms. Use light, dark, or system themes across desktop and mobile.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <strong>Review WhatsApp orders before booking</strong><br/>
      Inspect incoming messages, extraction warnings, and confirmation drafts. Customers reply YES to the summary before a ledger order is created.
    </td>
    <td width="50%" valign="top">
      <strong>Take the accounts with you</strong><br/>
      Print invoices, download customer statement PDFs, export CSV reports, and display amount-specific UPI QR codes for manual payment collection.
    </td>
  </tr>
</table>

AI extraction requires a configured provider key. WhatsApp requires separate Meta Cloud API setup and is disabled until enabled for that business. See [integration instructions][integration-link] and [verification boundaries](#current-boundaries).

## The platform

### 01 · See the working day at a glance

The overview brings unpaid invoices, recent collections, sales, and order activity together. Open a customer statement or record a collection directly from the dashboard shown above.

### 02 · Build an order from a customer list

Choose a customer and enter catalog items, or paste a message and upload an order photo. Extracted items remain an editable draft; unclear products and incompatible quantities require review.

<div align="center">

<img src="docs/images/order-import.png" alt="Create an order dialog with text and photo import controls and a sample customer list" width="680">

<sub>The screenshot shows the import interface and sample input, before extraction.</sub>

</div>

### 03 · Follow the order through billing

Move orders through packing and delivery, then open the generated invoice. Invoice details retain the values saved with the transaction, even when catalog prices or business settings change later.

<table>
  <tr>
    <td width="50%"><strong>Orders and delivery status</strong></td>
    <td width="50%"><strong>Invoice and remaining balance</strong></td>
  </tr>
  <tr>
    <td><img src="docs/images/orders.png" alt="OrderLedger orders list showing synthetic orders at received, packed, and delivered stages"></td>
    <td><img src="docs/images/invoice.png" alt="OrderLedger invoice with item quantities, saved prices, and a remaining balance"></td>
  </tr>
</table>

### 04 · Keep customer accounts within reach

Record a payment against one or several pending invoices. Collections settle the oldest unpaid invoices first unless specific allocations are supplied through the API. Payments cannot exceed the customer's remaining billed balance.

<table>
  <tr>
    <td width="50%"><strong>Customer balances and statements</strong></td>
    <td width="50%"><strong>The same workspace on mobile</strong></td>
  </tr>
  <tr>
    <td><img src="docs/images/customers.png" alt="Customer accounts with credit terms, balances, and statement actions"></td>
    <td align="center"><img src="docs/images/mobile.png" alt="OrderLedger overview on a mobile viewport with navigation and balance summaries" width="270"></td>
  </tr>
</table>

<sub>All screenshots use a disposable local database. They demonstrate the interface, not production usage or live Meta delivery.</sub>

<div align="right">

[Back to top](#readme-top)

</div>

## Engineering highlights

| Challenge | Implementation | Explore the source |
| :--- | :--- | :--- |
| Keep business records separate | Authenticated business scope in queries, with composite foreign keys to reject cross-business relationships. | [Schema](backend/src/database/migrations/001_initial_schema.sql) · [Authentication](backend/src/middleware/auth.middleware.ts) |
| Preserve historical bills | Snapshot product names, prices, units, credit terms, tax, and invoice settings instead of rebuilding old bills from today's catalog. | [Ledger snapshots](backend/src/database/migrations/005_ledger_snapshots.sql) · [Order repository](backend/src/repositories/order.repo.ts) |
| Prevent duplicate submissions | Transactional write receipts associate an idempotency key with its request and saved response for order/payment retries. | [Write receipts](backend/src/repositories/write-receipt.ts) · [Pending writes](frontend/src/api/pendingWrite.ts) |
| Keep collections consistent | PostgreSQL transactions and row locks protect payment allocation; validation caps payments at the unpaid billed balance. | [Payment repository](backend/src/repositories/payment.repo.ts) |
| Handle ambiguous AI output | Provider extraction is followed by catalog matching, unit checks, and warnings. Imported items require review before order creation. | [Order import](backend/src/services/order-import.service.ts) · [Catalog matching](backend/src/services/ai/catalog.matcher.ts) |
| Resume WhatsApp processing | PostgreSQL stores inbound events, jobs, retries, and processing leases. Signed webhook requests are checked before recording messages. | [Webhook routes](backend/src/routes/webhook.routes.ts) · [Worker](backend/src/services/whatsapp/whatsapp.worker.ts) |

These are implementation details readers can inspect in the repository; no production scale or performance benchmark is claimed.

## Architecture

```mermaid
flowchart TD
    USER[Business owner] --> UI[React + TypeScript workspace]
    UI --> API[Express API: authentication and validation]
    API --> SERVICES[Order, import, reporting and PDF services]
    API --> REPOS[Business-scoped repositories]
    SERVICES --> REPOS
    REPOS --> DB[(PostgreSQL)]
    SERVICES --> AI[Gemini / Groq extraction]
    META[Meta WhatsApp Cloud API] --> WEBHOOK[Signed inbound webhook]
    WEBHOOK --> QUEUE[PostgreSQL event and job records]
    QUEUE --> WORKER[WhatsApp worker]
    WORKER --> AI
    WORKER --> CONFIRM[Summary and customer confirmation]
    CONFIRM --> META
    WORKER --> SERVICES
    WORKER --> REPOS
    QUEUE --- DB
```

The frontend groups screens by business feature. Backend routes authenticate and validate requests, services coordinate workflows, and repositories handle persistence. Some CRUD routes call repositories directly; order and payment writes use database transactions. The WhatsApp worker runs alongside the API and uses PostgreSQL for its queue, without Redis.

<details>
<summary><strong>Repository structure</strong></summary>

```text
vendor-management-system-core/
├── frontend/
│   ├── src/features/          # Orders, customers, invoices, payments, reports, settings
│   ├── src/api/               # API connection, readiness checks, pending writes
│   ├── src/components/        # Shared UI, layout, and error boundaries
│   └── scripts/               # Browser acceptance and frontend regression checks
├── backend/
│   ├── src/routes/            # HTTP endpoints and webhooks
│   ├── src/services/          # Ledger workflows, AI, WhatsApp worker, PDFs
│   ├── src/repositories/      # Business-scoped data access
│   ├── src/database/          # PostgreSQL connection and SQL migrations
│   ├── src/tests/             # Regression tests and disposable database helpers
│   └── scripts/               # Local servers and compiled test runner
├── docs/                      # Screenshots, operating guide, technical reference
├── .github/workflows/         # Type checks, backend tests, and builds
├── start-local.mjs            # Local AI/WhatsApp simulator launcher
└── render.yaml                # Backend deployment blueprint
```

</details>

## Technology stack

| Layer | Technologies |
| :--- | :--- |
| Frontend | React 19, TypeScript, Vite, Tailwind CSS, Lucide icons |
| Backend | Node.js 22+, Express 4, TypeScript, Zod validation |
| Data | PostgreSQL, SQL migrations, `pg` connection pool |
| Authentication | JWT sessions, bcrypt password hashing, role checks |
| AI and messaging | Gemini / Groq provider adapters, Meta WhatsApp Cloud API |
| Documents and collection | PDFKit statement PDFs, printable invoices, locally generated UPI QR codes |
| Verification | Node.js test runner, disposable embedded PostgreSQL, Playwright browser scripts, GitHub Actions |
| Deployment configuration | Vercel frontend and Render backend |

## Setup

Use **Node.js 22 or newer**. The disposable walkthrough below needs no separately installed PostgreSQL server and no AI key for manual orders and billing.

```bash
git clone https://github.com/Arman-Khan-24/vendor-management-system-core.git
cd vendor-management-system-core
```

<details open>
<summary><strong>Terminal 1 · Disposable backend</strong></summary>

```bash
cd backend
npm ci
npm run dev:isolated
```

The API runs at **http://127.0.0.1:5100**, applies migrations, and uses a temporary PostgreSQL database. It does not use your application's `DATABASE_URL`.

</details>

<details open>
<summary><strong>Terminal 2 · Frontend</strong></summary>

From the repository root:

```bash
cd frontend
npm ci
npm run dev -- --host 127.0.0.1 --port 5173 --strictPort
```

Open **http://localhost:5173**. On the sign-in screen, choose **Server connection**, set the API address to **http://127.0.0.1:5100**, and test and save it. Choose **Create a business** to begin.

</details>

Add a customer and products, create an order, mark it packed and delivered, then open its invoice and record a payment. Stop both servers with **Ctrl+C**. Demo data is temporary; use a persistent PostgreSQL database for ongoing records.

<details>
<summary><strong>Text/photo extraction and the local WhatsApp simulator</strong></summary>

For text/photo import in the normal workspace, save your own Gemini or Groq credentials in **Settings → Connections**. Photo extraction requires an image-capable model.

For the dedicated WhatsApp simulator, configure your own provider credentials as described in the [local demo guide](docs/DOCUMENTATION.md#localhost-demo-with-gemini), stop the servers above, then run from the repository root:

```bash
node start-local.mjs
```

Open **http://127.0.0.1:5174**, choose **Open localhost demo**, then **WhatsApp inbox**. The simulator captures replies inside the app; it does not send messages through Meta. Provider calls use your configured account and may incur charges.

</details>

For a persistent database, business configuration, deployment, and browser test setup, see the [operations guide](docs/OPERATIONS.md).

## Development and verification

GitHub Actions runs backend test type checks, the compiled backend suite, and both production builds on pushes and pull requests. The badge above links to the actual workflow status.

```bash
# From backend/
npm run typecheck:tests
npm run test:compiled
npm run build

# From frontend/
npm run build
npm run test:api
```

Backend tests use disposable PostgreSQL and cover API regressions, settings, order import, payment behavior, PDFs, and WhatsApp processing. [Playwright scripts](frontend/scripts/) exercise local workflows, settings, payments, and responsive screens; their setup and artifact locations are documented in the [verification guide](docs/OPERATIONS.md#verification).

<details>
<summary><strong>Validation boundaries</strong></summary>

Local tests and simulator results do not establish production deployment health, real Meta delivery, or a successful migration of an existing customer's database. Historical live-provider checks are documented separately in the [technical reference](docs/DOCUMENTATION.md#5-verification--acceptance-history). Legacy diagnostics under `backend/src/tests/legacy/` are not the supported test suite; some make live provider calls or perform destructive database operations.

</details>

## Documentation

| Resource | What's inside |
| :--- | :--- |
| [Operations and development](docs/OPERATIONS.md) | Business setup, persistent database configuration, builds, deployment, and browser verification |
| [Technical reference](docs/DOCUMENTATION.md) | Integration setup, historical architecture milestones, audits, and acceptance records |
| [Backend API routes](backend/src/routes/) | Authentication, catalog, customers, orders, invoices, payments, reports, and webhooks |
| [Backend regression tests](backend/src/tests/) | Executable checks and isolated database helpers |
| [Browser verification scripts](frontend/scripts/) | Workflow, payment, settings, and responsive UI checks |
| [CI workflow](.github/workflows/verify.yml) | Automated checks run by GitHub Actions |

## Current boundaries

- **Financial scope:** one order-wide tax percentage, not a GST filing/compliance system. Money and quantities support up to two decimal places; reporting calendar boundaries use UTC.
- **Product scope:** procurement and stock tracking, returns, credit notes, cancellations, refunds, subscriptions, staff invitations, and password reset are not implemented.
- **Payment collection:** UPI QR codes prefill a payment request. Confirm receipt in your bank/UPI app before recording it; scanning a QR does not mark an invoice paid. Blank merchant settings show a labelled demo QR.
- **WhatsApp:** customer-initiated text and JPEG/PNG orders are supported in the implementation. Voice notes, documents, and proactive template notifications are not implemented. Free-form replies require an open customer service window. Real Meta delivery requires separate end-to-end validation.
- **AI:** extraction can be wrong. Ambiguous products, packaging, varieties, and quantities need review or clarification; provider configuration and availability affect results.
- **Large datasets:** list pagination limits visible rows, but the browser still loads records in API batches. This is not a benchmarked solution for large-scale datasets.

## FAQ

<details>
<summary><strong>Why is the repository called vendor-management-system-core?</strong></summary>

The application is branded **OrderLedger**. This repository contains its wholesale ordering and customer ledger implementation.

</details>

<details>
<summary><strong>Do I need AI or WhatsApp to use it?</strong></summary>

No. Catalog management, manual orders, invoices, payments, statements, and reports work independently of those integrations. Configure provider credentials when you want extraction, and Meta credentials when you want WhatsApp delivery.

</details>

<details>
<summary><strong>Can one payment settle several invoices?</strong></summary>

Yes. A collection can cover several pending invoices up to their combined remaining balance. The default allocation pays the oldest invoices first. New overpayments and advance payments are rejected.

</details>

<details>
<summary><strong>Can I reuse a setup for another business?</strong></summary>

Yes. Export and import a settings blueprint. It carries reusable configuration, while excluding customers, products, transactions, business identity, merchant UPI details, and provider secrets.

</details>

## Author

Built by **[Arman Khan](https://github.com/Arman-Khan-24)**.

[Explore the live app][demo-link] · [Browse the implementation](backend/src/) · [Report an issue][issues-link]

<div align="right">

[Back to top](#readme-top)

</div>

[demo-link]: https://orderledger-eight.vercel.app
[issues-link]: https://github.com/Arman-Khan-24/vendor-management-system-core/issues
[integration-link]: docs/DOCUMENTATION.md#meta-whatsapp-cloud-api-integration
[ci-link]: https://github.com/Arman-Khan-24/vendor-management-system-core/actions/workflows/verify.yml
[react-badge]: https://img.shields.io/badge/React-19-149eca?logo=react&logoColor=white
[typescript-badge]: https://img.shields.io/badge/TypeScript-5-3178c6?logo=typescript&logoColor=white
[node-badge]: https://img.shields.io/badge/Node.js-22%2B-5f8738?logo=nodedotjs&logoColor=white
[postgres-badge]: https://img.shields.io/badge/PostgreSQL-4169e1?logo=postgresql&logoColor=white
[ci-badge]: https://github.com/Arman-Khan-24/vendor-management-system-core/actions/workflows/verify.yml/badge.svg
