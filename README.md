<div align="center">
  <img src="./assets/banner.svg" alt="West Story — Saudi Bilingual E-Commerce Mobile Platform" width="100%" />
</div>

<br />

<div align="center">

[![App Store](https://img.shields.io/badge/App%20Store-Live-0D96F6?style=for-the-badge&logo=apple&logoColor=white)](https://apps.apple.com/app/id6835717040)
[![Google Play](https://img.shields.io/badge/Google%20Play-Live-414141?style=for-the-badge&logo=googleplay&logoColor=white)](https://play.google.com/store/apps/details?id=com.weststory.app)
[![Flutter](https://img.shields.io/badge/Flutter-iOS%20%26%20Android-02569B?style=for-the-badge&logo=flutter&logoColor=white)](https://flutter.dev)
[![Release](https://img.shields.io/badge/Release-v1.0.2%2B8-EC4899?style=for-the-badge)](#live-store-releases)
[![Architecture](https://img.shields.io/badge/Architecture-Feature--First%20Clean%20%2B%20BLoC-0F766E?style=for-the-badge)](#architecture-overview)

</div>

> **Commercial NDA Notice:** Production source code, API secrets, and client backend integrations remain private under commercial NDA. This public case study documents the live mobile architecture, engineering decisions, payment orchestration, and shipped storefront UI on the **Apple App Store** and **Google Play**.

---

## Live Store Releases

- **Apple App Store:** [West Story on App Store](https://apps.apple.com/app/id6835717040)
- **Google Play Store:** [West Story on Google Play (`com.weststory.app`)](https://play.google.com/store/apps/details?id=com.weststory.app)
- **Engineering Role:** Mobile Software Engineer (Flutter · Dart · iOS & Android)
- **Production Scope:** 9 Clean Architecture feature modules (`splash`, `auth`, `home`, `products`, `wishlist`, `cart`, `checkout`, `orders`, `notifications` / `profile`), full bilingual Arabic RTL & English LTR parity, Saudi payment orchestration, and Shorebird zero-downtime OTA releases.

---

## Featured Storefront Screens

<div align="center">
  <img src="./screenshots/promo/01-promo-banner.png" alt="West Story Promotional Banner" width="88%" />
</div>

<br />

| Home & Collections | Product Details | Shopping Bag |
| :---: | :---: | :---: |
| <img src="./screenshots/app-store/01-store.png" alt="Home Catalog" width="220" /> | <img src="./screenshots/app-store/05-store.png" alt="Product Details" width="220" /> | <img src="./screenshots/app-store/04-store.png" alt="Shopping Bag" width="220" /> |

| Multi-Gateway Checkout | Live Order Tracking | My Orders History |
| :---: | :---: | :---: |
| <img src="./screenshots/app-store/08-store.png" alt="Multi-Gateway Checkout" width="220" /> | <img src="./screenshots/app-store/09-store.png" alt="Order Tracking" width="220" /> | <img src="./screenshots/app-store/11-store.png" alt="My Orders" width="220" /> |

<details>
<summary>View All 25 App Store &amp; In-App Screenshots</summary>

### Brand Assets &amp; Store Promo (2)

| Promo Banner | App Store Icon (512x512) |
| :---: | :---: |
| <img src="./screenshots/promo/01-promo-banner.png" alt="Promo Banner" width="420" /> | <img src="./screenshots/promo/02-app-icon.png" alt="App Icon" width="160" /> |

### App Store High-Resolution Captures (11)

| 01 · Home Catalog | 02 · Wishlist | 03 · Notifications | 04 · Shopping Bag |
| :---: | :---: | :---: | :---: |
| <img src="./screenshots/app-store/01-store.png" alt="App Store 01" width="180" /> | <img src="./screenshots/app-store/02-store.png" alt="App Store 02" width="180" /> | <img src="./screenshots/app-store/03-store.png" alt="App Store 03" width="180" /> | <img src="./screenshots/app-store/04-store.png" alt="App Store 04" width="180" /> |

| 05 · Product Details | 06 · Auth &amp; Guest Flow | 07 · Branded Splash | 08 · Saudi Checkout |
| :---: | :---: | :---: | :---: |
| <img src="./screenshots/app-store/05-store.png" alt="App Store 05" width="180" /> | <img src="./screenshots/app-store/06-store.png" alt="App Store 06" width="180" /> | <img src="./screenshots/app-store/07-store.png" alt="App Store 07" width="180" /> | <img src="./screenshots/app-store/08-store.png" alt="App Store 08" width="180" /> |

| 09 · Tracking Timeline | 10 · Order Confirmed | 11 · Orders History |
| :---: | :---: | :---: |
| <img src="./screenshots/app-store/09-store.png" alt="App Store 09" width="180" /> | <img src="./screenshots/app-store/10-store.png" alt="App Store 10" width="180" /> | <img src="./screenshots/app-store/11-store.png" alt="App Store 11" width="180" /> |

### Live In-App Captures (12)

| 01 · RTL Notifications | 02 · Wishlist Grid | 03 · Fragrance Details | 04 · Bag Summary |
| :---: | :---: | :---: | :---: |
| <img src="./screenshots/in-app/01-screen.png" alt="In-App 01" width="180" /> | <img src="./screenshots/in-app/02-screen.png" alt="In-App 02" width="180" /> | <img src="./screenshots/in-app/03-screen.png" alt="In-App 03" width="180" /> | <img src="./screenshots/in-app/04-screen.png" alt="In-App 04" width="180" /> |

| 05 · Payment Options | 06 · Collections Menu | 07 · Confirmed + Banner | 08 · Paid via Moyasar |
| :---: | :---: | :---: | :---: |
| <img src="./screenshots/in-app/05-screen.png" alt="In-App 05" width="180" /> | <img src="./screenshots/in-app/06-screen.png" alt="In-App 06" width="180" /> | <img src="./screenshots/in-app/07-screen.png" alt="In-App 07" width="180" /> | <img src="./screenshots/in-app/08-screen.png" alt="In-App 08" width="180" /> |

| 09 · Order Status Steps | 10 · Social &amp; Phone Auth | 11 · Storefront Hero | 12 · Splash Launch |
| :---: | :---: | :---: | :---: |
| <img src="./screenshots/in-app/09-screen.png" alt="In-App 09" width="180" /> | <img src="./screenshots/in-app/10-screen.png" alt="In-App 10" width="180" /> | <img src="./screenshots/in-app/11-screen.png" alt="In-App 11" width="180" /> | <img src="./screenshots/in-app/12-screen.png" alt="In-App 12" width="180" /> |

</details>

---

## Architecture Overview

<div align="center">
  <img src="./assets/architecture.svg" alt="West Story Clean Architecture and Payment Flow" width="100%" />
</div>

Built with **Feature-First Clean Architecture**, **SOLID** principles, and **BLoC/Cubit** state management, isolating presentation widgets from Shopify GraphQL queries, REST microservices, local Hive caches, and multi-gateway payment SDKs.

```mermaid
flowchart TB
    subgraph Presentation["Presentation Layer (AR RTL / EN LTR)"]
        UI["Screens & Reusable Widgets\n(Montserrat + Tajawal Typography)"]
        CUBIT["Feature Cubits\n(Auth · Home · Products · Cart · Checkout · Orders)"]
    end

    subgraph Domain["Domain Layer"]
        UC["UseCases & Params"]
        ENT["Entities & Repository Contracts (dartz Either)"]
    end

    subgraph Data["Data & Platform Layer"]
        GQL["Shopify Storefront GraphQL"]
        REST["Backend REST API (Dio + Retrofit)"]
        CACHE["Hive & Flutter Secure Storage"]
        PAY["Payment Orchestrator\n(Moyasar · Apple Pay · STC Pay · Tabby · Tamara · COD)"]
        RT["Socket.IO + FCM + Shorebird OTA + Sentry"]
    end

    UI --> CUBIT --> UC --> ENT
    ENT -.-> GQL
    ENT -.-> REST
    ENT -.-> CACHE
    CUBIT --> PAY
    UI --> RT
```

---

## Key Engineering Challenges Solved

1. **Bilingual RTL/LTR & Typography Synchronization**
   - Engineered full Arabic (`Tajawal`) and English (`Montserrat`) layout parity across product cards, drawers, notifications, and checkout sheets without directional overflow or mirrored asset issues.
2. **Hybrid Shopify GraphQL + Custom REST Synchronization**
   - Combined `graphql_flutter` Storefront API queries for real-time catalog and variant browsing with `dio` + `retrofit` REST endpoints against a dedicated Node.js/TypeScript backend for authentication, order lifecycle, and webhook reconciliation.
3. **Saudi Multi-Gateway Checkout (`Moyasar`, `Tabby`, `Tamara`, `COD`)**
   - Unified Mada, Visa/Mastercard, Apple Pay, STC Pay, and BNPL providers (`tabby_flutter_inapp_sdk`, `tamara_flutter_sdk`) behind a clean `core/payment/` service boundary with deterministic confirmation handling.
4. **Passwordless WhatsApp OTP & Social Auth**
   - Implemented Saudi phone verification (`pinput` WhatsApp OTP) alongside `google_sign_in` and `sign_in_with_apple`, persisting encrypted session tokens in `flutter_secure_storage`.
5. **Real-Time Order Updates, Crash Telemetry & Zero-Downtime OTA**
   - Integrated `socket_io_client` + `firebase_messaging` for live order/promo alerts, `sentry_flutter` for production observability, and `shorebird` for instant Dart code-push patches between App Store and Google Play reviews.

---

## Tech Stack

| Category | Packages &amp; Services |
| :--- | :--- |
| **Framework &amp; Language** | Flutter (iOS &amp; Android), Dart (`^3.12.2`) |
| **State &amp; DI** | `flutter_bloc`, `equatable`, `get_it`, `dartz`, `freezed` |
| **Networking &amp; Real-Time** | `dio`, `retrofit`, `graphql_flutter`, `socket_io_client` |
| **Local Storage** | `hive`, `hive_flutter`, `flutter_secure_storage`, `shared_preferences` |
| **Payments** | `moyasar` (Mada / Apple Pay / STC Pay), `tabby_flutter_inapp_sdk`, `tamara_flutter_sdk` |
| **Auth &amp; Engagement** | `pinput` (WhatsApp OTP), `google_sign_in`, `sign_in_with_apple`, `firebase_messaging` |
| **Observability &amp; Release** | `sentry_flutter`, `shorebird`, `firebase_remote_config`, `package_info_plus` |

---

## Author

**Moatasem Nagy** — Mobile Software Engineer (Flutter · Dart · iOS &amp; Android)  
[GitHub](https://github.com/Moatasem-Official) · [LinkedIn](https://www.linkedin.com/in/eng-moatasem-nagy/) · `moatasemnagy3@gmail.com`
