<p align="left">
  <img src="./4RC-icon.png" alt="4RC" width="56" />
</p>

# 4RC — PC Parts Storefront, PC Builder & Order Management System

Built by **Group 56** for **COMP3500SEF (Software Engineering)** · Live at [store.4realcomputer.com](https://store.4realcomputer.com).

## What the project does

- **Storefront & PC Builder**: Browse a static PC parts catalogue, run live compatibility checks (such as CPU/motherboard socket matching), save guest builds locally in IndexedDB, and share builds via stateless URLs without exposing account data.
- **Customer Accounts & Orders**: Sign in passwordlessly (Google OAuth with PKCE or email OTP), sync saved builds across devices, and place orders with idempotency keys and stock reservation.
- **Staff Portal & Security**: Role-gated order lifecycle (accept, cancel with idempotent stock release, delete), MFA-protected (`AAL2`/`AAL3`) product and image management, and default-deny JWT verification in the Go API.

## Repositories

| Repository | Contents |
|---|---|
| [`website`](https://github.com/Comp3500-SoftwareEngineering/website) | Astro frontend, Go REST API, MongoDB models, Supabase Auth & tests |
| [`report`](https://github.com/Comp3500-SoftwareEngineering/report) | Final report (`report.pdf`), requirements traceability, test evidence & demo scripts |
| [`Presentation`](https://github.com/Comp3500-SoftwareEngineering/Presentation) | Final presentation slides (`Group56_Final_Video.pptx`, `Leon_Presentation.pptx`) |
