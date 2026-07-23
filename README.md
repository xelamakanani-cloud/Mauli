# Mauli
MAULI is a premium platform where people can learn, create, explore, and connect through online courses, cultural experiences, and outdoor adventures.

# MAULI

MAULI is a mobile-first React prototype for a premium Hawaiian-inspired learning, creator, freelance, GPS exploration, and community platform.

The app is built as a clickable product prototype using React, Vite, TypeScript, local storage, and a clean architecture that can later connect to real authentication, backend APIs, payments, media storage, and databases.

## Features

- Home dashboard with quick paths for Courses, Freelance, and GPS Mode
- Course marketplace and course detail pages
- Learn filters for Featured, Explore, Create, and Free
- Login page and interest quiz personalization
- Course progress tracking
- Freelance marketplace and freelancer profile
- GPS explore page with interactive placeholder map
- Community page
- User profile with Customer, Creator, and Owner roles
- Creator Studio for course creation
- Owner-only Hub for content management
- Owner approval queue for creator-submitted courses
- Owner Stats page with payout cart, pricing list, and course progress snapshot
- Local-storage persistence for prototype data

## Tech Stack

- React 18
- TypeScript
- Vite
- Lucide React icons
- CSS modules by convention through `src/styles.css`
- Browser local storage for prototype state

## Getting Started

Install dependencies:

```bash
pnpm install
```

Run locally:

```bash
pnpm dev
```

Open:

```text
http://127.0.0.1:5173
```

Build production files:

```bash
pnpm build
```

Preview the production build:

```bash
pnpm preview
```

## Demo Access

The prototype uses local role switching rather than real authentication.

- Customer: default public app access
- Creator: access to Creator Studio
- Owner: access to Owner Hub and Owner Stats

Owner PIN:

```text
2468
```

## GitHub Sharing

Recommended files to share for the MAULI app:

```text
index.html
package.json
pnpm-lock.yaml
pnpm-workspace.yaml
tsconfig.json
tsconfig.node.json
public/
src/
docs/MAULI_ARCHITECTURE.md
MAULI_README.md
.github/workflows/mauli-ci.yml
```

Generated folders should not be committed:

```text
node_modules/
dist/
.pnpm-store/
```

## Project Structure

```text
src/
  App.tsx        Main app shell, routes, role-gated screens, editors
  data.ts        Seed content and domain types
  main.tsx       React entry point
  styles.css     Visual system and responsive app styling

public/
  mauli-mark.svg App icon/mark

docs/
  MAULI_ARCHITECTURE.md Blueprint architecture for future production build
```

## Future Backend Path

The prototype is intentionally organized around replaceable local-storage state. A production implementation can add:

- Real authentication
- Role-based authorization
- API layer
- PostgreSQL database
- Object storage for images and videos
- Payment provider
- Creator payout system
- Owner approval workflows
- Search and recommendation services

See [docs/MAULI_ARCHITECTURE.md](docs/MAULI_ARCHITECTURE.md) for the recommended architecture.
