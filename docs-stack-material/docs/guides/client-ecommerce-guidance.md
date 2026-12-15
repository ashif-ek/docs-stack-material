---
title: Scalable E-commerce with Next.js and PostgreSQL
description: Plan and launch a cost-efficient Next.js store with PostgreSQL, reliable checkout, product SEO, structured data, monitoring and a monthly budget.
---

# Building a Cost-Efficient, Scalable E-commerce Platform

Follow a retailer selling a 750 ml steel bottle from catalog import to the first refund. The same SKU drives the search listing, product page, checkout and warehouse pick list.

Start with [discovery](#discovery-and-scope), trace the [payment flow](#35-payment-processing-webhook-lifecycle), or jump to [storefront SEO](#12-storefront-seo) and [launch checks](#13-launch-and-ongoing-operations).

!!! abstract "Core Philosophy"
    **"Build the simplest architecture that reliably solves the client's current business problem, while preserving a clear path for future growth."**
    
    Do not assume every retail business needs microservices, Kubernetes, or complex multi-region AWS infrastructure. Start with a **modular monolith** backed by **managed services** that minimize operational overhead and keep monthly costs predictable.

---

## 1. Client Scenario & Business Requirements

### Hypothetical Client Profile
A small-to-medium retail business launching an online storefront. They need a reliable, fast, SEO-friendly store that their internal team can manage without constant developer intervention, while keeping monthly infrastructure costs predictable.

### Discovery and scope

Ask the retailer to walk through a real order and a return before quoting. Agree on tests the client can perform.

| Decision | Example launch scope | Acceptance test |
| --- | --- | --- |
| Catalog | One warehouse, one currency, one SKU per size and color | Import the same file twice and get one row per SKU |
| Delivery | Domestic shipping by postcode and weight | Check a local address, a remote zone and an unsupported postcode |
| Pricing | Client supplies tax rules, coupon limits and rounding examples | Match checkout and invoice totals to an approved order |
| Operations | Staff pick paid orders and inspect returns | Staff can ship, refund and reconcile a test order |
| Migration | Preserve existing search traffic | Each valuable old URL reaches its equivalent in one redirect |

Compare the cost of configuring a hosted store with a custom build. If custom development wins, deliver one complete purchase before adding loyalty points or recommendations.

### Business Requirements
- **Catalog & Discovery:** Product catalog with categories, variants (size, color, SKU), image galleries, search, filtering, sorting, descriptions, and SEO metadata.
- **Customer Experience:** Registration, login, guest checkout, persistent shopping cart, optional wishlist, order history, and responsive mobile-first UI.
- **Transactions & Operations:** Checkout and payment integration, order management, inventory tracking, transactional email notifications, contact forms, admin dashboard, and CMS for editorial content.
- **Business & Governance:** Analytics, SEO-friendly product pages, manageable operational cost, and full client ownership of infrastructure.

### Engineering Objectives
1. **Minimum unnecessary infrastructure** — avoid premature distributed systems.
2. **Predictable operational costs** — transparent SaaS/PaaS tiers with clear scaling thresholds.
3. **Maintainable code** — strict TypeScript, clear separation of concerns, and modular boundaries.
4. **Strong security practices** — server-side price/stock validation, webhook signature verification, and least-privilege access.
5. **Client ownership & easy handover** — client-owned accounts, clean documentation, and reproducible deployments.

---

## 2. Recommended Technology Stack & Trade-offs

| Layer | Technology | Responsibility | Official Docs |
| :--- | :--- | :--- | :--- |
| **Frontend & Server** | Next.js (App Router) | UI, routing, SSR/ISR, Server Actions, Route Handlers | [nextjs.org/docs](https://nextjs.org/docs) |
| **Language** | TypeScript | End-to-end type safety across UI, API, and DB | [typescriptlang.org/docs](https://www.typescriptlang.org/docs/) |
| **Database** | PostgreSQL | Persistent relational & transactional data | [postgresql.org/docs](https://www.postgresql.org/docs/) |
| **Database Hosting** | Neon or Supabase | Managed PostgreSQL with connection pooling | [neon.com/docs](https://neon.com/docs) / [supabase.com/docs](https://supabase.com/docs) |
| **ORM** | Prisma or Drizzle | Type-safe database access and migrations | [prisma.io/docs](https://www.prisma.io/docs) / [orm.drizzle.team/docs](https://orm.drizzle.team/docs) |
| **CMS** | Sanity | Editorial content (banners, landing pages, lookbooks) | [sanity.io/docs](https://www.sanity.io/docs) |
| **Authentication** | Supabase Auth / Auth.js | Identity, sessions, OAuth, and RBAC | [authjs.dev](https://authjs.dev/) |
| **Image Management** | Cloudinary | Image storage, on-the-fly transformations, CDN | [cloudinary.com/documentation](https://cloudinary.com/documentation) |
| **Transactional Email** | Resend | Order confirmations, shipping updates, password resets | [resend.com/docs](https://resend.com/docs) |
| **Contact Forms** | Formspree | Simple marketing/support contact form submissions | [formspree.io/docs](https://formspree.io/docs/) |
| **Hosting** | Vercel | Edge network, serverless functions, preview deploys | [vercel.com/docs](https://vercel.com/docs) |
| **Payments** | Stripe / Razorpay | PCI-compliant payment processing & webhooks | [stripe.com/docs](https://stripe.com/docs) / [razorpay.com/docs](https://razorpay.com/docs/) |

### Key Technology Comparisons

#### Neon vs. Supabase
- **Neon:** Serverless PostgreSQL with database branching (great for preview environments), scale-to-zero on dev branches, and built-in PgBouncer connection pooling. Choose Neon if you only need pure PostgreSQL and want tight Vercel preview-branch workflows.
- **Supabase:** Managed PostgreSQL bundled with Auth, Storage, Realtime, and Row-Level Security (RLS). Choose Supabase if you want an integrated auth + database platform and don't want to manage a separate auth library.

#### Prisma vs. Drizzle
- **Prisma:** Schema-first (`schema.prisma`), polished migration CLI, intuitive relation queries, and strong DX. Slightly heavier runtime bundle in serverless environments (mitigated with Prisma Accelerate or driver adapters).
- **Drizzle:** TypeScript-first SQL-like query builder, zero-binary overhead, minimal cold-start impact in serverless/edge runtimes, and full SQL control. Choose Drizzle when raw query performance and minimal serverless bundle size are priorities.

#### Sanity vs. Database-Managed Content
- **Use Sanity** for rich editorial content: homepage hero banners, promotional campaigns, blog/lookbook articles, and SEO landing pages where marketing teams need live previews.
- **Keep transactional data in PostgreSQL:** Prices, stock counts, SKUs, orders, and cart items must live in PostgreSQL. **Never duplicate product pricing or inventory in the CMS**—PostgreSQL is the single source of truth.

#### Resend vs. Formspree
- **Resend** is for **transactional emails** triggered by application events (order confirmation, shipping notification, password reset) using verified custom domains (`SPF`/`DKIM`).
- **Formspree** is for **static/simple contact forms** (e.g., "Contact Us" or wholesale inquiries) without building backend form-spam pipelines. **Formspree is not a replacement for a transactional email system.**

#### Cloudinary vs. Supabase Storage
- **Cloudinary** excels at e-commerce media: automatic format negotiation (`WebP`/`AVIF`), responsive resizing (`w_800,q_auto,f_auto`), cropping, and global CDN delivery.
- **Supabase Storage** is simpler for general file uploads (PDFs, invoices) if you already use Supabase, though it lacks Cloudinary's advanced on-the-fly image transformation pipeline.

#### Next.js Server-Side vs. Dedicated Backend (FastAPI / Django)
- **Next.js Server Actions & Route Handlers** can handle catalog queries, cart mutations, checkout initiation and payment callbacks within the storefront deployment.
- **Dedicated Backend (FastAPI / Django)** becomes justified when you need long-running background jobs (e.g., heavy ML recommendations, bulk ERP inventory syncs), WebSockets, or complex Python data pipelines.

---

## 3. Complete System Architecture

### 3.1 High-Level System Architecture

```mermaid
flowchart LR
    Customer["Customer Browser"] --> NextJS["Next.js App Router (Vercel)"]
    Admin["Admin Browser"] --> NextJS
    NextJS --> ServerLogic["Server Actions & Route Handlers"]
    ServerLogic --> DB[("PostgreSQL (Neon / Supabase)")]
    ServerLogic --> Stripe["Payment Provider (Stripe / Razorpay)"]
    ServerLogic --> Sanity["Sanity CMS (Editorial)"]
    ServerLogic --> Cloudinary["Cloudinary (Media CDN)"]
    ServerLogic --> Resend["Resend (Transactional Email)"]
    Customer --> Formspree["Formspree (Contact Forms)"]
    Stripe -- "Signed Webhook" --> ServerLogic
```

### 3.2 User Authentication Flow

```mermaid
sequenceDiagram
    actor User
    participant Browser
    participant NextJS as Next.js Auth Route
    participant Auth as Auth Provider / DB
    User->>Browser: Submit login credentials
    Browser->>NextJS: POST /api/auth/login
    NextJS->>Auth: Verify password hash / OAuth token
    Auth-->>NextJS: Validated User + Role
    NextJS-->>Browser: Set HttpOnly, Secure, SameSite=Lax Cookie
    Browser->>NextJS: Subsequent request (cookie attached)
    NextJS->>NextJS: Verify session & RBAC before data access
```

### 3.3 Product Browsing & Data Retrieval

```mermaid
flowchart TD
    Req["Request: /products/slug"] --> Cache{"Next.js Cache / ISR"}
    Cache -- "Hit" --> Render["Serve Cached HTML"]
    Cache -- "Miss / Revalidate" --> FetchDB["Query PostgreSQL (Price, Stock, Variants)"]
    FetchDB --> FetchCMS["Query Sanity (Editorial Copy, Banners)"]
    FetchCMS --> Img["Resolve Cloudinary URLs (f_auto, q_auto)"]
    Img --> Render
```

### 3.4 Shopping Cart & Checkout Flow

```mermaid
sequenceDiagram
    actor Customer
    participant UI as Next.js Client
    participant Server as Server Action
    participant DB as PostgreSQL
    Customer->>UI: Add item / Update quantity
    UI->>Server: Mutate Cart (cartId / session)
    Server->>DB: Validate variant exists & stock >= qty
    DB-->>Server: Updated cart items
    Server-->>UI: Recalculated server-side subtotal
    Customer->>UI: Proceed to Checkout
    UI->>Server: Submit shipping address + coupon
    Server->>DB: Re-verify prices, coupon rules, and stock
```

### 3.5 Payment Processing & Webhook Lifecycle

```mermaid
sequenceDiagram
    actor Customer
    participant Server as Next.js Checkout
    participant DB as PostgreSQL
    participant Gateway as Stripe / Razorpay
    Customer->>Server: Initiate Payment
    Server->>DB: Create Order (status: PENDING)
    Server->>Gateway: Create PaymentIntent / Order (server-calculated total)
    Gateway-->>Customer: Render Payment UI
    Customer->>Gateway: Complete Payment
    Gateway-->>Server: POST /api/webhooks/payment (Signed)
    Server->>Server: Verify Webhook Signature
    Server->>DB: Match payment ID, amount and currency
    Server->>DB: Transaction: Claim event, lock order and allocate stock
    Server-->>Gateway: Acknowledge committed result
    Server->>Customer: Worker sends queued email for confirmed orders
```

### 3.6 Order Creation & Inventory Update (Concurrency Safe)

```mermaid
flowchart TD
    Start["Verified payment"] --> Tx["Begin transaction and claim unique event"]
    Tx --> Match{"New matching payment for locked pending order?"}
    Match -- "Duplicate" --> Commit
    Match -- "Mismatch or late charge" --> Review["Record exception and queue review"]
    Review --> Commit
    Match -- "Yes" --> Lock["Lock inventory rows in SKU order"]
    Lock --> Check{"available_qty >= order_qty?"}
    Check -- "No" --> Alert["Set NEEDS_REVIEW and queue refund review"]
    Alert --> Commit
    Check -- "Yes" --> Deduct["Update inventory & Insert inventory_movements"]
    Deduct --> Confirm["Set CONFIRMED and queue email"]
    Confirm --> Commit["COMMIT TRANSACTION"]
```

### 3.7 CI/CD Deployment Workflow

```mermaid
flowchart LR
    Dev["Developer"] -- "Push feature branch" --> GH["GitHub PR"]
    GH --> CI["GitHub Actions: Typecheck, Lint, Test, Build"]
    CI -- "Pass" --> Preview["Vercel Preview Deployment"]
    Preview -- "Review & Merge to main" --> Prod["Vercel Production Deployment"]
```

### 3.8 Client Infrastructure Ownership

```mermaid
flowchart TD
    Client["Client Business Identity (admin@clientdomain.com)"]
    Client --> GH["GitHub Organization"]
    Client --> Vercel["Vercel Team"]
    Client --> DB["Neon / Supabase Project"]
    Client --> Media["Cloudinary & Sanity"]
    Client --> Pay["Stripe / Razorpay & Domain"]
    Dev["Developer / Agency"] -. "Invited Collaborator (RBAC)" .-> GH
    Dev -. "Invited Collaborator (RBAC)" .-> Vercel
```

---

## 4. Database Architecture & Schema

### Entity-Relationship Diagram

```mermaid
erDiagram
    users ||--o| user_profiles : has
    users ||--o{ addresses : owns
    users |o--o{ orders : places
    users ||--o{ carts : has
    users ||--o{ wishlists : owns
    categories ||--o{ products : contains
    products ||--o{ product_variants : has
    products ||--o{ product_images : has
    product_variants ||--|| inventory : tracks
    inventory ||--o{ inventory_movements : logs
    carts ||--o{ cart_items : contains
    orders ||--o{ order_items : contains
    orders ||--o{ payments : has
    payments ||--o{ payment_events : logs
    coupons ||--o{ coupon_redemptions : tracks
```

### Sample PostgreSQL Schema (Core Transactional Tables)

This excerpt assumes existing `users` and `categories` tables with UUID keys. Add payment, event, stock movement and job tables before implementing fulfillment.

```sql
-- Money is stored in integer minor units (e.g., cents/paise) to avoid floating-point errors.
CREATE TABLE products (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    category_id UUID NOT NULL REFERENCES categories(id),
    name TEXT NOT NULL,
    slug TEXT UNIQUE NOT NULL,
    description TEXT,
    is_published BOOLEAN NOT NULL DEFAULT FALSE,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE TABLE product_variants (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    product_id UUID NOT NULL REFERENCES products(id) ON DELETE CASCADE,
    sku TEXT UNIQUE NOT NULL,
    title TEXT NOT NULL,
    price_minor INTEGER NOT NULL CHECK (price_minor >= 0),
    currency CHAR(3) NOT NULL DEFAULT 'USD',
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE TABLE inventory (
    variant_id UUID PRIMARY KEY REFERENCES product_variants(id) ON DELETE CASCADE,
    quantity_available INTEGER NOT NULL CHECK (quantity_available >= 0),
    updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

CREATE TABLE orders (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID REFERENCES users(id),
    guest_email TEXT,
    status TEXT NOT NULL CHECK (status IN ('PENDING', 'NEEDS_REVIEW', 'CONFIRMED', 'PROCESSING', 'SHIPPED', 'DELIVERED', 'CANCELLED', 'REFUNDED')),
    total_minor INTEGER NOT NULL CHECK (total_minor >= 0),
    currency CHAR(3) NOT NULL DEFAULT 'USD',
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- Historical snapshot of price and title at purchase time
CREATE TABLE order_items (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    order_id UUID NOT NULL REFERENCES orders(id) ON DELETE CASCADE,
    variant_id UUID NOT NULL REFERENCES product_variants(id),
    sku_snapshot TEXT NOT NULL,
    title_snapshot TEXT NOT NULL,
    unit_price_minor INTEGER NOT NULL CHECK (unit_price_minor >= 0),
    quantity INTEGER NOT NULL CHECK (quantity > 0)
);
```

### Critical Database Design Decisions
1. **Integer Minor Units:** Always store currency in minor units (`INTEGER` cents/paise) or `NUMERIC(12,2)`—never `FLOAT` or `DOUBLE PRECISION`.
2. **Historical Snapshots:** `order_items` stores `unit_price_minor` and `title_snapshot` at checkout time so future price edits never corrupt historical invoices.
3. **Preventing Overselling:** Use `CHECK (quantity_available >= 0)` combined with `SELECT ... FOR UPDATE` inside a database transaction.
4. **Never Store Raw Card Data:** Only store payment provider IDs (`payment_intent_id`, `status`, `amount_minor`).

---

## 5. Frontend & Backend Application Architecture

### Maintainable Next.js App Router Structure

```text
src/
  app/
    (store)/
      page.tsx              # Home / Featured catalog
      products/[slug]/      # Product detail (SSR + ISR)
      categories/[slug]/    # Category listing
      cart/                 # Cart page
      checkout/             # Checkout flow
      account/              # Order history & addresses
    admin/                  # Protected admin dashboard
    api/
      webhooks/payment/     # Signed payment webhook handler
  components/
    ui/                     # Reusable primitives (buttons, inputs)
    layout/                 # Header, footer, navigation
    product/                # Product cards, galleries, variant selectors
    cart/                   # Cart drawer, line items
  features/
    auth/
    catalog/
    cart/
    checkout/
    orders/
  lib/
    db/                     # Prisma/Drizzle client & transactions
    auth/                   # Session & RBAC helpers
    payments/               # Stripe/Razorpay SDK wrappers
    email/                  # Resend templates & client
    cloudinary/             # Signed upload & URL helpers
    validation/             # Zod schemas
```

### Example: Server-Side Order & Webhook Pattern

```typescript
// src/app/api/webhooks/payment/route.ts
import { NextRequest, NextResponse } from "next/server";
import { verifyWebhookSignature } from "@/lib/payments/verify";
import { fulfillOrderTransaction } from "@/features/orders/service";

export async function POST(req: NextRequest) {
  const rawBody = await req.text();
  const signature = req.headers.get("stripe-signature");

  if (!signature) {
    return NextResponse.json({ error: "Missing signature" }, { status: 400 });
  }

  const event = verifyWebhookSignature(rawBody, signature);
  if (!event) {
    return NextResponse.json({ error: "Invalid signature" }, { status: 400 });
  }

  if (event.type === "payment_intent.succeeded") {
    const payment = event.data.object;
    await fulfillOrderTransaction({
      eventId: event.id,
      paymentId: payment.id,
      amountMinor: payment.amount_received,
      currency: payment.currency.toUpperCase(),
    });
  }

  return NextResponse.json({ received: true }, { status: 200 });
}
```

---

## 6. E-commerce Business Workflows

### Cart & Checkout Integrity
- **Guest & Authenticated Carts:** Store a `cart_id` in an `HttpOnly` cookie for guests; upon login, merge guest `cart_items` into the user's active cart inside a transaction.
- **Server-Side Calculation:** **Never trust the frontend to send prices, discounts, or totals.** Always recompute subtotal, coupon discount, shipping, and tax on the server from PostgreSQL before creating the payment intent.

### Order State Machine

1. **Create a pending order.** Snapshot shipping, tax, discounts and line totals. Reuse a stable idempotency key for retries of the same payment attempt. Save the provider payment ID before handing control to the buyer.
2. **Process payment.** Claim the provider and event ID under a unique constraint inside the transaction. Skip duplicates. Lock the order and verify the payment, amount, currency and pending state even for a new event ID. Send late charges on cancelled orders to review.
3. **Confirm and dispatch.** Deduct all lines together and insert a confirmation job in the same transaction. Roll back on database failure and return a retryable error. A worker retries delivery using a stable job key without repeating the stock deduction.
4. **Ship and reconcile.** Move confirmed orders through processing, shipped and delivered. Save tracking and quantities. Compare captured payments and refunds with the ledger daily. Investigate unmatched charges before shipping.
5. **Handle returns.** Link each refund to its payment and returned lines. Count pending refunds against the refundable balance. Track partial refunds separately from shipment status. Mark a full refund complete after provider confirmation. Restock only inspected, sellable units.

!!! warning "Two buyers pay for the last bottle"
    This design allocates stock after payment. One buyer receives confirmation. The second order enters `NEEDS_REVIEW` and requires a refund if the store cannot fulfill it. For scarce items, reserve stock atomically before payment, expire abandoned holds and consume each valid hold once.

---

## 7. Authentication & Security Checklist

- **Sessions:** Use `HttpOnly`, `Secure`, `SameSite=Lax` cookies for session tokens.
- **RBAC & Admin Protection:** Enforce role checks (`user.role === 'ADMIN'`) inside every admin Server Action and Route Handler—never rely solely on hiding UI links.
- **Input Validation:** Validate all incoming payloads with **Zod** on the server.
- **ORM Caveat:** Using Prisma or Drizzle prevents standard SQL injection in parameterized queries, but **does not** protect against broken access control (IDOR), mass assignment, or raw SQL (`$queryRawUnsafe`) misuse.
- **Rate Limiting:** Apply rate limiting (e.g., Upstash Redis or Vercel WAF) on `/api/auth/*`, `/checkout`, and coupon validation endpoints.
- **Webhooks:** Always verify cryptographic signatures using the raw request body and enforce idempotency via `payment_events`.

---

## 8. Deployment, CI/CD & Client Ownership

### GitHub Actions CI Pipeline (`.github/workflows/ci.yml`)

```yaml
name: CI
on:
  pull_request:
    branches: [main]
jobs:
  validate:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: "20"
          cache: "npm"
      - run: npm ci
      - run: npx tsc --noEmit
      - run: npm run lint
      - run: npm test
      - run: npm run build
```

### Client Ownership & Handover
- **Client-Owned Accounts:** Create GitHub Organization, Vercel Team, Neon/Supabase, Sanity, Cloudinary, Resend, Stripe/Razorpay, and Domain Registrar accounts under the **client's business email** (e.g., `ops@clientdomain.com`).
- **Developer Access:** Invite developers as collaborators with role-based access and MFA enabled. Never share personal Gmail passwords.
- **Handover Package:** Deliver architecture docs, `.env.example` (no secrets), runbooks for backups/rollbacks, and remove temporary developer access upon project completion.

---

## 9. Performance, Scalability & Cost Analysis

### Progressive Scaling Stages
1. **Stage 1 (Initial Launch):** Next.js on Vercel + Managed PostgreSQL (Neon/Supabase) + Cloudinary CDN.
2. **Stage 2 (Growing Traffic):** Add composite PostgreSQL indexes (`orders(user_id, created_at)`, `products(category_id, is_published)`), enable connection pooling, and tune ISR caching.
3. **Stage 3 (Increasing Workloads):** Offload heavy tasks (bulk exports, invoice PDFs, ERP syncs) to background queues/workers (e.g., Upstash QStash / dedicated FastAPI worker) and add Redis caching if needed.
4. **Stage 4 (Large Scale):** PostgreSQL read replicas, dedicated search (Meilisearch/Algolia), and multi-region edge caching.

*Note: Registered users, daily active users (DAU), requests per second (RPS), and concurrent checkout users are distinct metrics—always measure actual bottlenecks before upgrading.*

### Illustrative Monthly Cost Model

Use current commercial quotes when preparing a proposal. The following invented inputs show how to separate infrastructure from transaction fees.

| Input | Example calculation | Monthly cost |
| --- | --- | ---: |
| Hosting, database and backups | Fixed plans | USD 60 |
| CMS, email, monitoring and domain | Monthly equivalent | USD 20 |
| Extra image delivery | 100 GB above allowance at USD 0.10/GB | USD 10 |
| Payment processing | 500 orders at USD 40 each, assuming 2.5% plus USD 0.30 per order | USD 650 |
| **Total** | **USD 90 infrastructure plus processing** | **USD 740** |

At 500 paid orders, infrastructure costs USD 0.18 per order. Including processing brings that to USD 1.48. Budget separately for maintenance labor, shipping, returns and taxes. At 250 orders with unchanged infrastructure spend, infrastructure alone rises to USD 0.36 per order.

Set alerts at 75% and 90% of the agreed infrastructure budget. If delivery costs rise, compare bytes per product view and cache hits before changing plans. If checkout slows, inspect database lock waits, pool saturation and provider latency separately.

---

## 10. Testing, Monitoring & Common Mistakes

### Critical Test Cases
- Duplicate checkout submission & duplicate payment webhook delivery (idempotency).
- Concurrent checkout for the last item in stock (must not oversell).
- Invalid/expired coupon codes and server-side price tampering attempts.
- Unauthorized access to `/admin` routes by standard customer accounts.

### Monitoring & Disaster Recovery
- **RPO (Recovery Point Objective):** Maximum acceptable data loss (e.g., 24 hours with daily backups, or minutes with Point-in-Time Recovery).
- **RTO (Recovery Time Objective):** Maximum acceptable downtime during an outage.
- **Practice:** Enable automated daily database backups, test restoration quarterly, and monitor uptime + error tracking (e.g., Sentry).

### Common Engineering Mistakes to Avoid
1. **Over-engineering early** with microservices or Kubernetes for a single-storefront SMB.
2. **Trusting frontend totals** instead of recomputing prices and discounts on the server.
3. **Ignoring webhook idempotency**, causing double order confirmations or double inventory deductions.
4. **Duplicating product prices/stock** in Sanity CMS instead of keeping PostgreSQL as the single source of truth.
5. **Using personal developer accounts** for client production infrastructure.

---

## 11. When to Choose an Alternative Architecture

- **Choose Shopify / WooCommerce** when the client has standard retail needs, limited budget, and no custom checkout or complex ERP integration requirements.
- **Choose Django or FastAPI** as a dedicated backend when the system requires heavy Python data processing, complex background workers, or multi-channel APIs beyond Next.js serverless limits.
- **Skip Sanity CMS** if the store has minimal editorial content and a simple PostgreSQL-backed admin form is sufficient.

---

## 12. Storefront SEO

### Map search intent to a page

Ask support what customers ask before buying. Combine those questions with internal search terms and existing Search Console queries. Assign each distinct need to one primary page.

| Shopper query | Destination | What earns the click and helps the buyer |
| --- | --- | --- |
| stainless steel bottles | `/categories/steel-bottles` | Compare capacities, lid styles and prices, then link to each product |
| Trail 750 ml blue bottle | `/products/trail-750-blue` | Show the exact SKU, photos, price, availability, delivery estimate and return terms |
| which bottle fits my backpack | `/guides/bottle-sizing` | Give measured diameters and a pocket measuring guide with links to suitable models |

Link from home to the category and from there to each product using ordinary `<a href>` links. Include a visible breadcrumb back to the category. Link the sizing guide near the size selector. A shopper should be able to find the bottle without using site search.

For the product, use a descriptive title such as **Trail 750 ml Blue Stainless Steel Bottle | Ridge**. Write a short description using verified details. Show the dimensions, lid type and care instructions in readable HTML. Use image alt text such as “Blue Trail bottle with the flip lid open” for that view. Give decorative images empty alt text.

### Decide which URLs belong in search

| URL or condition | Storefront behavior |
| --- | --- |
| Published product or category | Return 200, use an absolute self-canonical URL and include it in the sitemap |
| Tracking parameters | Point the canonical to the equivalent clean page and use clean internal links |
| Color or size | For a single shared page, let a URL preselect the variant and canonicalize to the base product. For distinct pages like the blue bottle, provide unique content, matching offers and self-canonicals |
| Pagination | Give each page a URL and its own canonical. Provide sequential links even when the UI uses infinite scroll |
| Filters and sorting | Promote useful combinations to curated categories. Avoid generating links to every possible combination. Use `noindex` on crawlable utility results that should stay out of search |
| Cart, checkout and internal search | Exclude from the sitemap and apply `noindex`. Require authentication and authorization for private order and account data |
| Temporarily sold out | Keep the useful page live, show alternatives and update the offer to `OutOfStock` |
| Permanently retired | Redirect to a genuine equivalent with 301. Otherwise retain a useful archive or return 404/410 and remove obsolete links and sitemap entries |

Google needs to crawl a page to read its `noindex` directive. Check the [indexing guidance](https://developers.google.com/search/docs/crawling-indexing/block-indexing), [e-commerce URL examples](https://developers.google.com/search/docs/specialty/ecommerce/designing-a-url-structure-for-ecommerce-sites) and [pagination patterns](https://developers.google.com/search/docs/specialty/ecommerce/pagination-and-incremental-page-loading) when reviewing routing rules.

### Implement product metadata and structured data

In `app/products/[slug]/page.tsx`, load one published product snapshot for the metadata, visible page and offer. Return a real 404 for an unknown slug. The example assumes one independently listed SKU per page, a trusted production origin and USD prices stored in cents.

```tsx
import type { Metadata } from "next";

type Listing = {
  slug: string;
  sku: string;
  name: string;
  summary: string;
  imageUrl: string;
  priceMinor: number;
  available: number;
};

function productUrl(p: Listing) {
  return "https://shop.example.com/products/" + encodeURIComponent(p.slug);
}

export function listingMetadata(p: Listing): Metadata {
  const url = productUrl(p);
  return {
    title: p.name + " | Ridge",
    description: p.summary,
    alternates: { canonical: url },
    openGraph: { url, title: p.name, description: p.summary, images: [p.imageUrl] },
  };
}

export function ProductSchema({ product: p }: { product: Listing }) {
  const data = {
    "@context": "https://schema.org",
    "@type": "Product",
    name: p.name,
    description: p.summary,
    sku: p.sku,
    image: [p.imageUrl],
    offers: {
      "@type": "Offer",
      url: productUrl(p),
      priceCurrency: "USD",
      price: (p.priceMinor / 100).toFixed(2),
      availability: p.available > 0
        ? "https://schema.org/InStock"
        : "https://schema.org/OutOfStock",
    },
  };
  return (
    <script
      type="application/ld+json"
      dangerouslySetInnerHTML={{ __html: JSON.stringify(data).replace(/</g, "\\u003c") }}
    />
  );
}
```

Keep these helpers in a separate module. Return `listingMetadata(product)` from the route's `generateMetadata` and render `<ProductSchema product={product} />` beside the visible product details. Replace the example origin and brand. For a multi-currency store, format each amount using its currency's minor-unit exponent.

**Acceptance test.** Publish SKU `TRAIL-750-BLU` with `price_minor = 2499` and one unit. Check that the page, JSON-LD and checkout all show USD 24.99. Buy the last unit. After commit, invalidate the product and category caches, update any Merchant Center feed and verify that the page and offer both show sold out. Test a restock in reverse.

Use the [Next.js JSON-LD guide](https://nextjs.org/docs/app/guides/json-ld) and [Google merchant listing requirements](https://developers.google.com/search/docs/appearance/structured-data/merchant-listing) for implementation details. Run the rendered page through the [Rich Results Test](https://search.google.com/test/rich-results). Valid markup establishes eligibility without guaranteeing a search feature.

### Publishing and migration checklist

1. Stage catalog imports by SKU. Flag missing images, invalid prices and duplicate keys. Preview additions and removals. Separate editorial imports from stock updates so a stale file cannot undo sales.
2. Generate `app/sitemap.ts` from published canonical URLs, including categories and buying guides. Use meaningful modification dates. Reference the sitemap in `app/robots.ts`. Keep previews access-controlled.
3. Export old landing URLs before migration. Map them to new destinations, update internal links and test for chains, loops and redirects to unrelated pages.
4. Verify the production domain in the client's [Search Console](https://search.google.com/search-console/about). Submit the sitemap and inspect a category, a deep product and a redirected URL. Compare Google's selected canonical with the intended one.
5. If using Merchant Center, keep a stable item ID per SKU. Check the landing URL, image, currency, price and stock against the feed after promotions and imports. Assign a staff member to review rejected items.

### Mobile performance

Measure category and product templates separately. At the 75th percentile of real visits, aim for LCP within 2.5 seconds, INP within 200 ms and CLS at or below 0.1. Review mobile and desktop independently using the [Core Web Vitals guidance](https://web.dev/articles/vitals).

- **Slow main image (LCP)** — serve a correctly sized image in the initial HTML and avoid lazy-loading the main product photo.
- **Slow interactions (INP)** — profile variant selection and cart updates. Defer nonessential chat and analytics work.
- **Layout shifts (CLS)** — reserve space for photos, promotions and delivery messages before they load.

---

## 13. Launch and ongoing operations

### Release rehearsal

| When | Owner | Evidence required |
| --- | --- | --- |
| Before cutover | Engineer | Restore a backup into an isolated database, record elapsed time and verify sample orders and stock |
| Before cutover | Store manager | Complete a mobile guest order, failed payment, retry, shipment and return in test mode |
| At cutover | Engineer | Pause old writes, reconcile final stock and order changes, switch traffic and check production indexing directives |
| First hour | Engineer and manager | Verify an authorized live purchase, webhook, inventory movement, confirmation email and refund |
| First week | Marketing | Review indexed pages, broken links, feed errors and organic landing pages against the pre-launch baseline |

If payments succeed without orders, pause checkout and preserve incoming payment records. Roll back the application to a compatible release, reconcile provider transactions against the database and replay missing work idempotently. Verify a complete purchase before reopening. Restoring an old database over new orders can lose sales.

### Measure discovery through purchase

Track `view_item_list`, `select_item`, `view_item`, `add_to_cart`, `begin_checkout`, `purchase` and `refund`. Use the same SKU throughout. Record a purchase from confirmed payment with a stable transaction ID. Reloading a thank-you page must leave the purchase count unchanged. Keep names, emails and addresses out of analytics.

For example, 1,000 organic landing sessions, 80 sessions with a cart addition, 40 with checkout started and 24 with a purchase give an **8% add-to-cart rate**, **60% checkout completion** and **2.4% session conversion**. Count each session once per step and use the same cohort and time window.

| Weekly observation | First investigation |
| --- | --- |
| Impressions fall after migration | Inspect redirects, response codes, canonical selection and accidental indexing blocks |
| Impressions hold but clicks drop | Compare query mix, position, titles and offer accuracy by page |
| Product visits hold but cart additions fall | Check stock by variant, mobile controls and delivery information |
| Checkout starts hold but purchases fall | Compare payment failures and shipping quotes with confirmed database orders |
| Analytics sales fall while paid orders hold | Check consent state, event delivery and transaction ID deduplication |

At handover, have the client publish a SKU, change its price, verify its search preview, issue a refund and find the monthly bill. Record the owner and escalation contact for each workflow. Review search performance weekly and infrastructure cost per paid order monthly.
