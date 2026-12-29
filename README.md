<a id="top"></a>

<div align="center">

<img src="src/app/icon.png" width="96" alt="Amazoo">

<h1>Amazoo</h1>

<p><b>A complete demo store where NoosGuard is tried out</b></p>

<p>From browsing, cart and checkout to administration and live operations.<br>A learning project, not affiliated with Amazon.</p>

<p>
<img src="https://img.shields.io/badge/Next.js-15-000000?style=flat-square&logo=nextdotjs&logoColor=white" alt="Next.js 15">
<img src="https://img.shields.io/badge/React-19-61DAFB?style=flat-square&logo=react&logoColor=black" alt="React 19">
<img src="https://img.shields.io/badge/TypeScript-5-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript 5">
<img src="https://img.shields.io/badge/Tailwind_CSS-3-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white" alt="Tailwind CSS 3">
<img src="https://img.shields.io/badge/Drizzle-ORM-C5F74F?style=flat-square&logo=drizzle&logoColor=black" alt="Drizzle ORM">
<img src="https://img.shields.io/badge/PostgreSQL-or_PGlite-4169E1?style=flat-square&logo=postgresql&logoColor=white" alt="PostgreSQL or PGlite">
<img src="https://img.shields.io/badge/Playwright-E2E-2EAD33?style=flat-square" alt="Playwright E2E">
<img src="https://img.shields.io/badge/payments-sandbox-F5A623?style=flat-square" alt="payments sandbox">
</p>

<p>
<a href="#install"><b>Install</b></a> · <a href="#usage"><b>Usage</b></a> · <a href="#architecture"><b>Architecture</b></a> · <a href="https://github.com/Noosforge-Laboratory/noosguard"><b>NoosGuard</b></a> · <a href="#documentation"><b>Documentation</b></a> · <a href="README.vi.md"><b>Tiếng Việt</b></a>
</p>

</div>

---

> **Status:** v1.0. Test payments only.

> **Authors:** Nguyễn Huỳnh Đăng Nhựt ([@nhdnhut](https://github.com/nhdnhut)) · Hoàng Lê Khiêm ([@hoanglekhiem1-lab](https://github.com/hoanglekhiem1-lab))

> **Why we built it**
>
> Testing [NoosGuard](https://github.com/Noosforge-Laboratory/noosguard) properly needs a store with a real cart, stock, orders and payments. Amazoo is that store, and also where the team learned to build a complete shop.

![Storefront home page](docs/images/amazoo-home.jpg)

| Product | Checkout | Admin |
|---|---|---|
| ![Product page](docs/images/amazoo-product.jpg) | ![Checkout](docs/images/amazoo-checkout.jpg) | ![Admin dashboard](docs/images/amazoo-admin.jpg) |

Screenshots use the seeded demo data.

## Features

| Part | What it does |
|---|---|
| **Storefront** | Products, a guest cart that merges when you sign in, promo codes, wishlists |
| **Checkout** | The server calculates every price; a double click still creates one order |
| **Stock** | Reserved per SKU inside one transaction, so it cannot be oversold |
| **Payment methods** | Stripe, a card gateway (Visa, Mastercard, Napas) and PayQR |
| **Admin** | Products, orders, customers, promotions and role-based access |
| **Operations** | Live events and an audit log |

## Architecture

```mermaid
flowchart LR
  shop["Shopper"] --> app["Next.js 15<br/>App Router · API"]
  admin["Admin"] --> app
  app --> db[("PostgreSQL<br/>PGlite for development")]
  app -- "SDK" --> ng["NoosGuard"]
  app --> pay["Stripe · CARD · PayQR"]
  pay -- "signed webhook" --> app
```

| Layer | Implementation |
|---|---|
| Interface and API | Next.js 15 App Router, React 19, Tailwind CSS |
| Data | Drizzle ORM; PGlite on your computer, PostgreSQL when deployed |
| Sign-in | Session tokens stored as hashes, passwords with `scrypt` |
| Payments | One adapter per method, with verified webhook signatures |
| Operations | Server-sent events |

More in [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md).

## Install

You need Node.js `>= 20.18.0`. PostgreSQL is not required: for development, Amazoo uses an embedded PostgreSQL (PGlite) in `./.data/postgres`, and switches to a real server when you set `DATABASE_URL=postgresql://...`.

```bash
git clone https://github.com/Noosforge-Laboratory/amazoo.git
cd amazoo
cp .env.example .env
npm install
npm run db:setup     # create the tables and load sample data
```

## Usage

```bash
npm run dev
```

- **Store**: `http://localhost:3000`
- **Admin**: `http://localhost:3000/admin`
- **Health check**: `http://localhost:3000/api/health`

### Development accounts

For your own computer only. Do not use these passwords anywhere else.

| Role | Email | Password | Capabilities |
| :--- | :--- | :--- | :--- |
| `SUPER_ADMIN` | `superadmin@amazoo.local` | `AmazooAdmin!2026` | Full access, payment credentials, banks, users, roles |
| `ADMIN` | `admin@amazoo.local` | `AmazooOps!2026` | Store ops, products, inventory, orders, customers, promotions |
| `ORDER_MANAGER` | `orders@amazoo.local` | `AmazooOrder!2026` | Order lifecycle, shipments, returns, customer order read |
| `PRODUCT_MANAGER` | `catalog@amazoo.local` | `AmazooProd!2026` | Products, categories, brands, inventory adjustments |
| `FINANCE` | `finance@amazoo.local` | `AmazooFin!2026` | Payment ledger, bank transfer reconciliation, refunds, analytics |
| `CUSTOMER` | `alex.customer@amazoo.local` | `AmazooShop!2026` | Storefront purchasing, saved addresses, personal order history |
| `CUSTOMER` | `maria.customer@amazoo.local` | `AmazooShop!2026` | Second customer account for cross-account isolation testing |

Sample promo codes: `WELCOME10` (10% off $50+), `SAVE25` ($25 off $150+), `AUDIO15` (15% off Audio & Headphones).

### Payments

1. Sign in as `SUPER_ADMIN` (`superadmin@amazoo.local`) and navigate to **`/admin/settings/payments`**.
2. **Visa / Mastercard / Napas Card Gateway (`CARD`)**:
   - Configure Merchant ID (`CARD_MERCHANT_ID`), Access Key (`CARD_ACCESS_KEY`), and Webhook Secret (`CARD_WEBHOOK_SECRET`) in `/admin/settings/payments` or environment variables.
   - Secrets are encrypted at rest via AES-256-GCM (`SECRETS_ENCRYPTION_KEY`) and never exposed to browsers.
   - **Sandbox Mode**: Enables `/checkout/card-gateway/[paymentId]` with Visa/Mastercard/Napas BIN auto-detection and sandbox test cards that trigger signed HMAC-SHA256 payloads through the production webhook verifier (`/api/webhooks/CARD`).
   - **Production Mode**: Enforced by `validateProductionProviderCredentials()` to require valid merchant credentials.
3. **PayQR Instant Bank QR (`PAYQR`)**:
   - Add or update your receiving bank account (Bank Code, Napas BIN e.g. `970436` for Vietcombank, Account Number, Account Holder Name, PayQR toggle).
   - At checkout, Amazoo generates an EMVCo / Napas247 QR payload with a verified CRC-16/CCITT-FALSE checksum and unique transfer reference (`PAYQR_WEBHOOK_SECRET` optional for automated bank webhook verification).
   - Unreconciled PayQR transfers stay `PENDING` until an incoming signed webhook arrives or a `FINANCE` / `SUPER_ADMIN` user reconciles it on `/admin/payments` or `/admin/orders/[id]` (marking `environmentMode = MANUAL_RECONCILED` with audit attribution).

### Tests

```bash
npm run typecheck
npm test              # PGlite in memory
npm run build
npm run test:e2e      # Playwright, needs the build first
```

### Deployment (Docker and PostgreSQL)

1. Generate strong secrets with `openssl rand -hex 32` for `SESSION_SECRET` and `SECRETS_ENCRYPTION_KEY`.
2. Set `APP_MODE=production`, `DATABASE_URL` and `NEXT_PUBLIC_APP_URL`.
3. Start PostgreSQL and Amazoo. The container runs the migrations when it starts.

   ```bash
   docker compose up -d --build
   ```

4. Create the roles and first settings. With `APP_MODE=production` there are no demo orders.

   ```bash
   docker compose exec amazoo npm run db:seed
   ```

5. Configure real bank accounts and gateway credentials in `/admin/settings/payments` before switching a provider to `PRODUCTION`.

## Limits

- A learning and demo project. Do not take real money with it without a careful review of your own.
- The accounts and passwords above are public. Do not use them on a server that others can reach.

## Documentation

| Document | Content |
|---|---|
| [ARCHITECTURE.md](docs/ARCHITECTURE.md) | Tables, stock, orders, payments and security |
| [Changelog](CHANGELOG.md) | What changed in each version |

## Contributing

Read the [contributing guide](https://github.com/Noosforge-Laboratory/.github/blob/main/CONTRIBUTING.md).

## Security

Please do not open a public issue for a security problem. Read the [security policy](https://github.com/Noosforge-Laboratory/.github/blob/main/SECURITY.md).

## License

This repository has no license yet. The team is asking every author to agree to Apache-2.0 in [pull request #10](https://github.com/Noosforge-Laboratory/amazoo/pull/10).

---

<p align="center"><sub>Built by <b><a href="https://github.com/Noosforge-Laboratory">Noosforge</a></b> · <a href="#top">Back to top ↑</a></sub></p>
