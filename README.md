<div align="center">
  <img src="./assets/banner.svg" alt="West Story — Saudi Bilingual E-Commerce Mobile Platform" width="100%" />
  <br /><br />
  <img src="./assets/logo.png" alt="West Story Official App Logo" width="140" />
</div>

<br />

<div align="center">

[![App Store](https://img.shields.io/badge/App%20Store-Live-0D96F6?style=for-the-badge&logo=apple&logoColor=white)](https://apps.apple.com/app/west-story/id6835717040)
[![Google Play](https://img.shields.io/badge/Google%20Play-Live-414141?style=for-the-badge&logo=googleplay&logoColor=white)](https://play.google.com/store/apps/details?id=com.weststory.app)
[![Flutter](https://img.shields.io/badge/Flutter-iOS%20%26%20Android-02569B?style=for-the-badge&logo=flutter&logoColor=white)](https://flutter.dev)
[![Release](https://img.shields.io/badge/Release-v1.0.2%2B8-EC4899?style=for-the-badge)](#live-store-releases)
[![Architecture](https://img.shields.io/badge/Architecture-Feature--First%20Clean%20%2B%20BLoC-0F766E?style=for-the-badge)](#architecture-overview)

</div>

> **Why This Is a `-showcase` Repository (Source Code Private):** To protect client IP, NDA commitments, proprietary backend endpoints, and live commercial payment keys, the production **West Story** Flutter and backend repositories remain **Private**. This public showcase documents the verified mobile architecture, engineering trade-offs, payment orchestration, and 12 live storefront screens backed by the shipped **Apple App Store** and **Google Play** releases.  
> **Explore More:** [GitHub Portfolio](https://github.com/Moatasem-Official) · [Aljar L-Aljar Showcase](https://github.com/Moatasem-Official/aljar-delivery-showcase) · [EduEye Showcase](https://github.com/Moatasem-Official/edueye-smart-school-showcase) · [Open-Source Clean BLoC Blueprint (Full Code)](https://github.com/Moatasem-Official/flutter-clean-bloc-blueprint)

---

## Live Store Releases

- **Apple App Store:** [West Story on App Store](https://apps.apple.com/app/west-story/id6835717040)
- **Google Play Store:** [West Story on Google Play](https://play.google.com/store/apps/details?id=com.weststory.app)
- **Backend &amp; Real-Time Architecture:** **Shopify Storefront GraphQL + Private Backend REST API &amp; Webhooks** (`Dio` + `Retrofit` REST endpoints &amp; `Socket.IO` real-time updates)
- **Engineering Role:** Mobile Software Engineer (Flutter · Dart · iOS &amp; Android)
- **Production Scope:** 9 Clean Architecture feature modules (`splash`, `auth`, `home`, `products`, `wishlist`, `cart`, `checkout`, `orders`, `notifications` / `profile`), full bilingual Arabic RTL &amp; English LTR parity, Saudi payment orchestration, and Shorebird zero-downtime OTA releases.

---

## Application Overview & Brand Banner

<div align="center">
  <img src="./screenshots/promo/01-promo-banner.png" alt="West Story Promotional Banner" width="100%" />
</div>

## App Screenshots

<details>
<summary>View All 12 Live In-App Screens</summary>

<table>
  <tr>
    <td align="center"><strong>01 · Splash</strong><br /><img src="./screenshots/in-app/12-screen.png" alt="Screen 01 — Splash" width="180" /></td>
    <td align="center"><strong>02 · Sign In &amp; OTP</strong><br /><img src="./screenshots/in-app/10-screen.png" alt="Screen 02 — Sign In &amp; OTP" width="180" /></td>
    <td align="center"><strong>03 · Home Storefront</strong><br /><img src="./screenshots/in-app/11-screen.png" alt="Screen 03 — Home Storefront" width="180" /></td>
    <td align="center"><strong>04 · Catalog &amp; Collections</strong><br /><img src="./screenshots/in-app/06-screen.png" alt="Screen 04 — Catalog &amp; Collections" width="180" /></td>
  </tr>
  <tr>
    <td align="center"><strong>05 · Product Details</strong><br /><img src="./screenshots/in-app/03-screen.png" alt="Screen 05 — Product Details" width="180" /></td>
    <td align="center"><strong>06 · Wishlist</strong><br /><img src="./screenshots/in-app/02-screen.png" alt="Screen 06 — Wishlist" width="180" /></td>
    <td align="center"><strong>07 · Shopping Bag</strong><br /><img src="./screenshots/in-app/04-screen.png" alt="Screen 07 — Shopping Bag" width="180" /></td>
    <td align="center"><strong>08 · Multi-Gateway Checkout</strong><br /><img src="./screenshots/in-app/05-screen.png" alt="Screen 08 — Multi-Gateway Checkout" width="180" /></td>
  </tr>
  <tr>
    <td align="center"><strong>09 · Order Confirmed</strong><br /><img src="./screenshots/in-app/07-screen.png" alt="Screen 09 — Order Confirmed" width="180" /></td>
    <td align="center"><strong>10 · Orders &amp; Payment Proof</strong><br /><img src="./screenshots/in-app/08-screen.png" alt="Screen 10 — Orders &amp; Payment Proof" width="180" /></td>
    <td align="center"><strong>11 · Order Timeline</strong><br /><img src="./screenshots/in-app/09-screen.png" alt="Screen 11 — Order Timeline" width="180" /></td>
    <td align="center"><strong>12 · Notifications</strong><br /><img src="./screenshots/in-app/01-screen.png" alt="Screen 12 — Notifications" width="180" /></td>
  </tr>
</table>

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
        REST["Private Backend REST API & Webhooks\n(Dio + Retrofit)"]
        CACHE["Hive & Flutter Secure Storage"]
        PAY["Payment Orchestrator\n(Moyasar · Apple Pay · STC Pay · Tabby · Tamara · COD)"]
        RT["Socket.IO Real-Time Events\n+ FCM + Shorebird OTA + Sentry"]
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
   - Combined `graphql_flutter` Storefront API queries for real-time catalog and variant browsing with `dio` + `retrofit` REST endpoints using **Shopify Storefront GraphQL + Private Backend REST API &amp; Webhooks** for authentication, order lifecycle, and payment reconciliation.
3. **Saudi Multi-Gateway Checkout (`Moyasar`, `Tabby`, `Tamara`, `COD`)**
   - Unified Mada, Visa/Mastercard, Apple Pay, STC Pay, and BNPL providers (`moyasar`, `tabby_flutter_inapp_sdk`, `tamara_flutter_sdk`) behind a clean `core/payment/` service boundary with deterministic confirmation handling.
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
[GitHub](https://github.com/Moatasem-Official) · [LinkedIn](https://www.linkedin.com/in/eng-moatasem-nagy/) · [moatasemnagy3@gmail.com](mailto:moatasemnagy3@gmail.com)
