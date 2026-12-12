<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/assets/banner-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="docs/assets/banner-light.svg">
  <img alt="Campus Portal — the Angular client of the campus microservices platform" src="docs/assets/banner-light.svg" width="100%">
</picture>

<p align="center">
  <a href="#overview">Overview</a> ·
  <a href="#structure">Structure</a> ·
  <a href="#authentication">Authentication</a> ·
  <a href="#getting-started">Getting started</a> ·
  <a href="#next-steps">Next steps</a>
</p>

## Overview

Campus Portal is the web client of a university management platform. It talks to [campus-microservices](https://github.com/Chouaibmoumnii/campus-microservices) through a single API gateway and gives staff a back-office to manage **courses, exams, planning, absences, enrolments and complaints**, plus a public front office and role-based dashboards. It was built as a team project in the software-engineering track at ESPRIT.

## Stack

| | |
|---|---|
| Framework | Angular 15, TypeScript, RxJS |
| UI | Angular Material (dialogs, tables, forms), Chart.js |
| Auth | JWT stored client-side, attached by an HTTP interceptor |
| Backend | Spring Cloud Gateway on `http://localhost:8081` |

## Structure

```mermaid
flowchart TB
  App["AppModule<br/>routing · auth interceptor"]
  App --> Front["front-office<br/>public pages (lazy)"]
  App --> Back["back-office-micro<br/>staff back-office (lazy)"]
  App --> Auth["login · register · profile<br/>role boards: user / moderator"]
  Back --> M1["Courses"] & M2["Exams"] & M3["Planning"] & M4["Absences"] & M5["Enrolments"] & M6["Complaints"]
  M1 & M2 & M3 & M4 & M5 & M6 --> S["services-micro<br/>one HttpClient service per backend service"]
  S --> GW["API Gateway :8081"]
```

- **Lazy-loaded feature modules** for the front office and the back-office, so the public pages do not ship back-office code.
- **One service per microservice** (`src/app/services-micro`), mirroring the gateway routes (`/cours`, `/examen`, `/planification`, `/absences`, `/inscriptions`, `/reclamation`).
- **Dialog-based CRUD**: each entity has create and update dialogs built with Angular Material.
- An earlier module for a university-housing back-office (universities, residences, blocks, rooms, reservations) is still in `src/app/back-office` but no longer routed.

## Authentication

```mermaid
sequenceDiagram
  participant U as User
  participant A as Angular app
  participant G as API Gateway
  U->>A: sign in
  A->>G: POST /api/auth/signin
  G-->>A: JWT + roles
  A->>A: store token (TokenStorageService)
  A->>G: API calls with Authorization: Bearer …
  G-->>A: data, filtered by role
```

`AuthInterceptor` adds the bearer token to every request; the UI shows the user or moderator board depending on the roles returned at sign-in.

## Getting started

Requires Node.js 18 and the Angular CLI 15.

```bash
npm install
npx ng serve      # http://localhost:4200
```

Start the gateway and services from [campus-microservices](https://github.com/Chouaibmoumnii/campus-microservices) first; without them the app loads but lists stay empty.

## Next steps

- Move the API base URL to Angular environments instead of hard-coded `localhost:8081`.
- Remove the unrouted housing module or extract it into its own project.
- Replace the theme's vendored assets with npm dependencies to slim the repository.
- Upgrade to standalone components and the current Angular release.
- Component tests for the dialogs and an e2e smoke test.

---

<sub>Team project · <a href="https://github.com/Chouaibmoumnii">Chouaib Moumni</a> and teammates.</sub>
