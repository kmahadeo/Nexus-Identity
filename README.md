# Nexus Identity

**Passwordless identity & access platform** — passkeys, TOTP, and an encrypted credential vault, built as a white-label product.

![React 18](https://img.shields.io/badge/React-18-61dafb?logo=react&logoColor=white)
![TypeScript 5](https://img.shields.io/badge/TypeScript-5-3178c6?logo=typescript&logoColor=white)
![Vite 5](https://img.shields.io/badge/Vite-5-646cff?logo=vite&logoColor=white)
![Tailwind CSS 3](https://img.shields.io/badge/Tailwind_CSS-3-06b6d4?logo=tailwindcss&logoColor=white)
![Cloudflare Pages](https://img.shields.io/badge/Cloudflare-Pages_Functions-f38020?logo=cloudflare&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-PostgreSQL-3fcf8e?logo=supabase&logoColor=white)
![Stripe](https://img.shields.io/badge/Stripe-Billing-635bff?logo=stripe&logoColor=white)

---

> **This is a public showcase.** The code is not published here. This page describes a complete, working product whose full source lives in a private repository and is offered for sale as an exclusive-rights asset. See [Acquisition](#acquisition) below.

Nexus Identity is a complete identity and access management application: users sign in with FIDO2/WebAuthn passkeys or TOTP, keep credentials in a client-side AES-256-GCM encrypted vault, and administer teams, roles, policies, and audit trails across 45 screens. It ships with Stripe billing rails, transactional email, SSO (Google, Apple, SAML, Okta/Entra OAuth), and an institutional design system with dark and light themes — approximately 36,500 lines of TypeScript/React, designed from the start to be rebranded from a single configuration file and operated under your own name.

## Feature highlights

- **Passkey authentication** — real FIDO2/WebAuthn registration and assertion ceremonies; platform and hardware authenticators, with authenticator (AAGUID) detection
- **TOTP multi-factor auth** — genuine RFC 6238 implementation; works with Google Authenticator, Microsoft Authenticator, and any standard app
- **Encrypted vault** — AES-256-GCM via the Web Crypto API with PBKDF2-SHA-256 key derivation at 600,000 iterations; re-verification gate (passkey or TOTP) after 30 minutes. TOTP seeds are also encrypted at rest before leaving the browser.
- **Billing rails** — Stripe Checkout, Customer Portal, and a signature-verified webhook recording subscription state server-side
- **SSO** — Google OAuth, Apple Sign-In with server-side token exchange, a SAML 2.0 ACS endpoint, Okta/Entra ID OAuth connect
- **Governance** — role-based access control (5 roles), just-in-time access grants, conditional access rules, break-glass emergency access, audit logging synced to the database
- **Teams** — shared vaults, member management, tasks, chat, and documents
- **Tiered plans** — five plans mapped to feature flags and seat counts
- **White-label by design** — one config file (`brand.config.ts`) carries the product identity; deploys on Cloudflare Pages + Supabase with no server to manage

Some enterprise-facing surfaces (SCIM directory sync, behavioral biometrics, certain vendor federation cards) are UI demonstrations rather than live integrations. The full codebase documents feature status honestly, item by item, in a Real-vs-Demo matrix — buyers get the complete accounting.

## Screenshots

![Landing page](docs/screenshots/landing.png)

_More screens (dashboard, encrypted vault, passkeys, billing, admin) available to vetted buyers._

## Design system

The UI is built on an institutional Tailwind CSS design system — Radix-based components, a restrained graphite palette with a single accent, consistent typography and spacing, WCAG-conscious contrast, and dark/light themes — applied uniformly across all 45 screens, with error boundaries on every page.

## Tech stack

| Layer | Technology |
|---|---|
| Frontend | React 18, TypeScript 5, Vite 5, Tailwind CSS 3, Radix UI components, TanStack Query |
| Backend | Cloudflare Pages Functions (serverless) |
| Database | Supabase (PostgreSQL), migrations included |
| Billing | Stripe (Checkout, Customer Portal, verified webhooks) |
| Email | Brevo via server-side proxy |
| Cryptography | Web Crypto API (AES-256-GCM, PBKDF2, WebAuthn/ES256) |

## Acquisition

The complete, maintained product is offered for sale as an **exclusive-rights asset (full IP transfer)**: the web application, the serverless backend, the database schema and migrations, buyer documentation (setup, architecture, integration guides, a security-hardening plan, and a line-level functional audit), full git history, and a bonus experimental React Native companion app.

- **Listing:** _Acquire.com — link to be added_
- **Contact:** [kmahadeo on GitHub](https://github.com/kmahadeo)

Serious buyers receive access to the full documentation set — including the architecture document's Real-vs-Demo matrix and known-limitations disclosure — before any commitment.

## License

Proprietary. All rights reserved. No license, express or implied, is granted to use, copy, modify, or distribute the contents of this repository or the product it describes. All rights transfer to the purchaser upon acquisition. See [`LICENSE`](LICENSE).
