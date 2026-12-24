# Fisher Aquarium and Pet Shop

**English** · [Español](README.es.md)

E-commerce platform for a physical pet store in El Salvador: a website, an admin panel, an Android app and the API behind them. I was the **full-stack technical lead** of a five-person team. We built it for a real client between July and December 2026, as part of the Systems Implementation course at Universidad de Sonsonate.

`Next.js 16` · `React 19` · `NestJS 12` · `PostgreSQL` · `Prisma 7` · `Kotlin + Jetpack Compose` · `Playwright`

> **Status: pilot.** The client accepted it in November 2026. As of December 23, 2026, the online store is in maintenance mode: it has not opened to the public and takes no orders. The source code is private; this repository is the case study. [Read the technical summary (PDF, 6 pages)](docs/pdf/fisher-aquarium-en.pdf).

![Store home page](assets/screenshots/home.png)

## Project Showcase

| Catalog | Checkout |
|---|---|
| ![Product catalog with filters by pet, category and brand](assets/screenshots/catalog.png) | ![One-page checkout with card, bank transfer and Nequi](assets/screenshots/checkout.png) |
| Filter by pet, category and brand | One page, three payment methods; the server sets the final price |
| **Payment review** | **Orders** |
| ![Queue of bank transfers awaiting verification](assets/screenshots/admin-payments.png) | ![Order list with statuses](assets/screenshots/admin-orders.png) |
| Staff approve transfers from a queue, with keyboard shortcuts | Search, filters and CSV export |

**Android app**

![Android app: welcome, catalog, product page and cart](assets/screenshots/android-store.png)

<details>
<summary>More: Android orders and adoption, product page, sales reports and mobile web</summary>

![Android app: payment, order confirmation, order tracking and pet adoption](assets/screenshots/android-orders.png)
![Product page with size options](assets/screenshots/product.png)
![Sales reports by period and payment method](assets/screenshots/admin-reports.png)
![Home, catalog and product page on a phone](assets/screenshots/mobile-web.png)

</details>

<sub>The interface is in Spanish, for its users. All orders, people and figures shown are fictitious.</sub>

## Project Overview

- **Goal:** let a local store sell online and manage catalog, orders, payments and service requests in one place.
- **Scope:** 69 pages, 149 HTTP handlers, 39 data models and a native Android app, all sharing one API.
- **My role:** architecture, API, payments, security and delivery, plus most of the website.

## Problem & Solution

| Problem | Solution |
|---|---|
| Two customers buying the last unit | Stock is reserved with a conditional write, in the same transaction that creates the order |
| Customers pay by card, bank transfer or Nequi | Signed webhook for cards; a human review queue for the rest |
| Selling live animals online is illegal | Pets have no price or stock in the database, so the sale cannot be recorded |
| Unreliable mobile connections | Optimistic cart with ordered retries; a lost response does not sign the customer out |

## Technical Architecture

![Website and Android app talk to the NestJS API, which uses PostgreSQL and external services](assets/diagrams/01-contexto-en.svg)

| Layer | Technology |
|---|---|
| Website and panel | Next.js 16, React 19, TypeScript, Tailwind 4, on Vercel |
| API | NestJS 12, Prisma 7, Docker on Railway |
| Data | PostgreSQL 18, also used for the email outbox and idempotency keys |
| Android | Kotlin, Jetpack Compose, Hilt, Retrofit |
| Integrations | Wompi (cards), Cloudflare R2, Firebase, Resend, Google Sign-In, Sentry |

The website's types are generated from an OpenAPI 3.1 contract, so a breaking change fails the build.

## Key Features

- **Checkout that does not trust the client.** The API recalculates price, stock and delivery. If something changed, it responds 409 with a new quote for the customer to accept.
- **Verified card payments.** Each webhook is checked by signature, looked up again at the gateway and compared against the order total.
- **An order state machine.** The API sends each order's allowed next steps, so the panel only shows buttons that will work. [See the diagram](assets/diagrams/06-estados-en.svg).
- **Email that survives a failed send.** Notices are saved with the status change and retried; each order gets only the ones that still matter.
- **Staff security.** Mandatory two-factor sign-in, fixed-length sessions, roles and an audit log.

## Technical Decisions

| Decision | Alternative | Why | Cost |
|---|---|---|---|
| Modular monolith | Splitting into services | An order, its stock and the cart fit in one transaction | Everything scales and deploys together |
| PostgreSQL for outbox and idempotency | Redis or a queue | Less infrastructure to run for a small store | Assumes a single API instance |
| Payment call outside the transaction | Calling the gateway inside it | A slow third party never holds a database connection | If it fails, the order must be voided and stock returned |
| NestJS and Next.js | Laravel with Filament, Django | The team had no PHP or Python web experience | More panel code written by hand |

### What I found when I audited it

I audited the system in December 2026, after the client had accepted it. I logged 25 issues and reproduced 14 of them in an isolated copy, under harsher conditions than normal use. Seven are now fixed and two are partly fixed. Two examples:

| Test | Before | After |
|---|---|---|
| Same order sent 5 times at once | 5 orders | 1 order |
| 48 orders, half with their products in reverse order | 28 errors from deadlocks | 0 errors |

The remaining issues are tracked privately, and those that require it must be resolved before launch. The [technical summary](docs/pdf/fisher-aquarium-en.pdf) explains both fixes.

## My Contributions

I led the technical work and built:

- **API:** data model, orders, stock, payments, authentication and email.
- **Website and panel:** purchase flow, cart synchronization, administration and tests.
- **Android:** session handling, catalog, checkout, push notifications and release security.
- **Quality:** continuous integration, the concurrency audit and this documentation.

Built with **Erick Martínez** (Android visual design, search and reviews), **Leslie Escobar** (website and panel redesign), **Josué Flores** (form validation) and **Mario Rodríguez** (project team).

## Results

- **2,175 automated tests** on the website and API, all passing in CI, plus 174 test functions in the Android app.
- **117 of them drive a real browser** against the real API and database.
- **87% statement coverage** on the website. The API's is not measured.
- **Accepted by the client** against 14 criteria in November 2026.

There are no traffic or sales figures because the store has not opened, and load has not been tested.

---

<sub>© 2026 the authors. All rights reserved. Name and screenshots are shown for portfolio purposes. The logo is demo artwork, not the business's real branding, and the customer and order data is fictitious.</sub>
