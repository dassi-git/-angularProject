# Chinese Auction Raffle System – Angular Client

![Angular](https://img.shields.io/badge/Angular-21-DD0031)
![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6)
![Team project](https://img.shields.io/badge/team_project-4_developers-blue)

The front end of a raffle management system for Chinese auctions: participants browse donated gifts and buy tickets, and managers run the draw and track sales.

**Backend (ASP.NET Core Web API):** [dassi-git/raffle-management-api](https://github.com/dassi-git/raffle-management-api)

<p align="center">
  <img src="docs/demo.gif" alt="Buying raffle tickets, running the raffle as admin, the winner and the income report" width="900">
</p>
<p align="center"><sub>Demo with Hebrew and English subtitles · <a href="docs/demo.webm">sharper video (webm)</a></sub></p>

## Features

**Participants**
- Gift catalog with a ticket quantity selector
- Cart, checkout and order history
- Registration and login

**Managers** (`/admin`)
- Donor and gift management
- Running raffles per gift
- Sales and purchases reports

**General**
- Dark / light theme, saved between visits
- Toast notifications and a global loading overlay

## Front-end architecture

- **Standalone components** with Angular signals and `computed` state for reactive filtering.
- **Lazy loading** – the cart, order history and the whole admin area (dashboard and five pages) are separate chunks, loaded only when opened.
- **Route guards** – `AuthGuard` protects the cart and orders; `AdminGuard` protects the admin area and all of its child routes.
- **Functional HTTP interceptors**, applied to every request:
  - `loadingInterceptor` – drives the global loading overlay
  - `authInterceptor` – attaches the JWT
  - `httpErrorInterceptor` – turns HTTP errors into user-facing messages

## Getting started

Requirements: Node.js 20+, and the [API](https://github.com/dassi-git/raffle-management-api) running locally.

```bash
git clone https://github.com/dassi-git/raffle-management-client.git
cd raffle-management-client
npm install
npm start          # http://localhost:4200
```

The API address is set in `src/environments/environment.ts` (default `http://localhost:5226/api`, the API's development port).

| Script | Purpose |
|---|---|
| `npm start` | Development server |
| `npm run build` | Production build |

## Project structure

```
src/app/
  catalog/       Gift catalog and quantity selector
  components/    Pages: cart, orders, login, admin (donors, gifts, raffles, reports), shared UI
  services/      API services, auth, interceptors, loading and toast state
  models/        TypeScript interfaces for API data
  shared/        Directives
```

## Team

Built as a team project by [dassi-git](https://github.com/dassi-git), [chaya-git739](https://github.com/chaya-git739), [t0583243197](https://github.com/t0583243197) and [Tzippora-git](https://github.com/Tzippora-git).
