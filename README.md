# West Story (ويست ستوري) — Saudi E-Commerce Mobile Case Study

[![App Store](https://img.shields.io/badge/App%20Store-Live-0D96F6?style=for-the-badge&logo=apple&logoColor=white)](https://apps.apple.com/app/id6835717040)
[![Google Play](https://img.shields.io/badge/Google%20Play-Live-414141?style=for-the-badge&logo=googleplay&logoColor=white)](https://play.google.com/store/apps/details?id=com.weststory.app)
[![Flutter](https://img.shields.io/badge/Flutter-iOS%20%26%20Android-02569B?style=for-the-badge&logo=flutter&logoColor=white)](https://flutter.dev)
[![Architecture](https://img.shields.io/badge/Architecture-Feature--First%20Clean%20%2B%20BLoC-0F766E?style=for-the-badge)](#architecture-overview)

> **Public Case Study Repository:** Source code, keys, and client backend integrations remain private under commercial NDA. This repository documents the production mobile architecture, engineering trade-offs, and live storefront experience shipped to the **Apple App Store** and **Google Play**.

---

## Live Store Releases

- **Apple App Store:** [West Story on App Store](https://apps.apple.com/app/id6835717040)
- **Google Play Store:** [West Story on Google Play (`com.weststory.app`)](https://play.google.com/store/apps/details?id=com.weststory.app)
- **Role:** Mobile Software Engineer (Flutter · Dart · iOS & Android)
- **Scope:** 9 feature modules (`auth`, `splash`, `home`, `products`, `wishlist`, `cart`, `checkout`, `orders`, `profile`, `notifications`), full bilingual Arabic/English RTL/LTR experience, Saudi payment orchestration, and OTA release management.

---

## Showcase Screenshots

| Promo Banner | Smart Shopping (AR RTL) |
| :---: | :---: |
| ![West Story Promo Banner](./screenshots/01-promo-banner.png) | ![West Story Shopping](./screenshots/02-promo-shopping.png) |

| Home Catalog | Wishlist | Shopping Bag | Product Details |
| :---: | :---: | :---: | :---: |
| ![Home Screen](./screenshots/03-home-screen.png) | ![Wishlist Screen](./screenshots/04-wishlist-screen.png) | ![Shopping Bag](./screenshots/05-shopping-bag.png) | ![Product Details](./screenshots/06-product-details.png) |

---

## Architecture Overview

Built with **Feature-First Clean Architecture**, **SOLID** principles, and **BLoC/Cubit** state management, isolating UI widgets from Shopify/backend transport details and payment SDKs.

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
   - Engineered full Arabic (`Tajawal`) and English (`Montserrat`) layout parity across product cards, bottom navigation, drawers, and checkout sheets without directional overflow or mirrored icon glitches.
2. **Dual GraphQL + REST Synchronization with Shopify**
   - Combined `graphql_flutter` storefront queries for rich catalog/variant browsing with `dio` + `retrofit` REST endpoints against a dedicated Node.js/TypeScript backend for authentication, order lifecycle, and payment webhooks.
3. **Saudi Multi-Gateway Checkout (`moyasar`, `tabby`, `tamara`, COD)**
   - Unified Mada, Visa/Mastercard, Apple Pay, STC Pay, and BNPL providers (`tabby_flutter_inapp_sdk`, `tamara_flutter_sdk`) behind a clean `core/payment/` service abstraction with deterministic confirmation handling.
4. **Passwordless WhatsApp OTP & Social Auth**
   - Implemented frictionless Saudi phone verification (`pinput` WhatsApp OTP) alongside `google_sign_in` and `sign_in_with_apple`, storing session credentials in `flutter_secure_storage`.
5. **Real-Time Order Updates, Crash Telemetry & Zero-Downtime OTA**
   - Integrated `socket_io_client` + `firebase_messaging` for live order/promo notifications, `sentry_flutter` for production crash observability, and `shorebird` for instant Dart code-push patches between store reviews.

---

## Tech Stack

| Category | Packages & Services |
| :--- | :--- |
| **Framework & Language** | Flutter (iOS & Android), Dart (`^3.12.2`) |
| **State & DI** | `flutter_bloc`, `equatable`, `get_it`, `dartz`, `freezed` |
| **Networking & Real-Time** | `dio`, `retrofit`, `graphql_flutter`, `socket_io_client` |
| **Local Storage** | `hive`, `hive_flutter`, `flutter_secure_storage`, `shared_preferences` |
| **Payments** | `moyasar` (Mada / Apple Pay / STC Pay), `tabby_flutter_inapp_sdk`, `tamara_flutter_sdk` |
| **Auth & Engagement** | `pinput` (WhatsApp OTP), `google_sign_in`, `sign_in_with_apple`, `firebase_messaging` |
| **Observability & Release** | `sentry_flutter`, `shorebird`, `firebase_remote_config`, `package_info_plus` |

---

## Author

**Moatasem Nagy** — Mobile Software Engineer (Flutter · Dart · iOS & Android)  
[GitHub](https://github.com/Moatasem-Official) · [LinkedIn](https://www.linkedin.com/in/eng-moatasem-nagy/) · `moatasemnagy3@gmail.com`
