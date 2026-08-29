<div align="center">

<img src="./assets/logo.png" alt="GMS Logo" width="120" />

# GMS — Get My Service

Flutter · FastAPI · PostgreSQL Service Marketplace

![Status](https://img.shields.io/badge/Status-In%20Development-yellow)
![License](https://img.shields.io/badge/License-Proprietary-lightgrey)
![Last Commit](https://img.shields.io/github/last-commit/vmkrathish/GMS)
![Repo Size](https://img.shields.io/github/repo-size/vmkrathish/GMS)

</div>

---

**Proprietary Software — © 2026 M K Rathish. All Rights Reserved.**
Not open source. See [`LICENSE`](./LICENSE) before viewing, running, or referencing any part of this project.

## About

- **Name**: GMS — Get My Service
- **Type**: Dual-role local service marketplace
- **Model**: Book a service OR provide one — same app, switch roles anytime
- **Inspired by**: Amazon/Flipkart (marketplace), Swiggy/Zomato (booking), Rapido (live discovery)
- **Stack**: Flutter, FastAPI, PostgreSQL, OSRM, JWT + bcrypt
- **Highlight**: GPS-verified discovery + real driving directions, not just straight-line distance

## Key Features

- **Real authentication** — bcrypt-hashed passwords, live inline validation on password change
- **Two-step booking verification** — provider acceptance plus a required advance payment (simulated); unlimited reschedule negotiation; full booking timeline
- **Live discovery map** — GPS-verified, shows active providers within 50km by default, autocomplete search with keyboard navigation, category-emoji markers, nearby-alternative suggestions on empty results
- **Location-aware recommendations** — Home/Current toggle, nearest-to-farthest (KNN-style) ordering capped at 50km for on-site trades; remote-friendly work stays unbounded
- **Real driving directions** — Google-Maps-style route view via OSRM, with road distance, drive time, and route drawn on the map; booking-card routes always reflect the location saved at booking time
- **Real-time-ish chat** — presence indicators, read receipts, day separators, unread badge
- **Full-app refresh** — tap the logo to refresh the current tab; re-tap the active tab to reload it
- Self-growing search suggestions, public profile pages, real photo uploads, full booking audit timeline

## Screenshots

> Add screenshots or a short demo GIF here, e.g. `docs/screenshots/home.png`, `docs/screenshots/map.png`, `docs/screenshots/booking-timeline.png`

## Tech Stack

**Languages**

![Python](https://img.shields.io/badge/-Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Dart](https://img.shields.io/badge/-Dart-0175C2?style=flat-square&logo=dart&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/-PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)

**Mobile & Frontend**

![Flutter](https://img.shields.io/badge/-Flutter-02569B?style=flat-square&logo=flutter&logoColor=white)
![Android](https://img.shields.io/badge/-Android-3DDC84?style=flat-square&logo=android&logoColor=white)

**Backend & APIs**

![FastAPI](https://img.shields.io/badge/-FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![SQLAlchemy](https://img.shields.io/badge/-SQLAlchemy-D71F00?style=flat-square&logo=python&logoColor=white)
![JWT](https://img.shields.io/badge/-JWT-000000?style=flat-square&logo=jsonwebtokens&logoColor=white)
![OSRM](https://img.shields.io/badge/-OSRM-6E4C13?style=flat-square)

**Database**

![PostgreSQL](https://img.shields.io/badge/-PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![Supabase](https://img.shields.io/badge/-Supabase-3FCF8E?style=flat-square&logo=supabase&logoColor=white)

**DevTools**

![Git](https://img.shields.io/badge/-Git-F05032?style=flat-square&logo=git&logoColor=white)
![GitHub](https://img.shields.io/badge/-GitHub-181717?style=flat-square&logo=github&logoColor=white)
![VS Code](https://img.shields.io/badge/-VS%20Code-007ACC?style=flat-square&logo=visualstudiocode&logoColor=white)
![Render](https://img.shields.io/badge/-Render-46E3B7?style=flat-square&logo=render&logoColor=white)

## Project Structure
