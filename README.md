# ANTIBODY (অ্যান্টিবডি)

A bilingual (**Bangla & English**) browser game teaching first-time digital users how to recognize and survive Dhaka's mobile-money and phone scams.

**Live Demo:** [https://antibody-game.vercel.app](https://antibody-game.vercel.app)

![TypeScript](https://img.shields.io/badge/TypeScript-5.4-3178c6?style=flat-square&logo=typescript&logoColor=white)
![React](https://img.shields.io/badge/React-18-61dafb?style=flat-square&logo=react&logoColor=black)
![Fastify](https://img.shields.io/badge/Fastify-API-000000?style=flat-square&logo=fastify)
![SQLite](https://img.shields.io/badge/SQLite-better--sqlite3-003B57?style=flat-square&logo=sqlite)

## Key Features

- **Bilingual Scam Defense Scenarios:** Play interactive Dhaka mobile-money and phone scam encounters in Bangla or English.
- **Full-Stack Architecture:** Modular pnpm monorepo with shared TypeScript schemas (`@antibody/shared`), Fastify API (`@antibody/api`), and React/Vite web client (`@antibody/web`).
- **Secure Backend Foundations:** Argon2 password hashing, JWT access/refresh tokens, Zod validation, and SQLite persistence with backup script.
- **Automated Testing:** Unit and API integration test suite powered by Vitest and Supertest.

## Tech Stack

- **Frontend:** React 18, Vite, Tailwind CSS, custom SVG illustrations, `Tiro Bangla` / `Hind Siliguri` / `Newsreader` / `IBM Plex Mono`
- **Backend:** Fastify, Zod, Argon2, `better-sqlite3`
- **Tooling:** TypeScript, pnpm workspaces, Vitest, Supertest, Docker

## Local Setup

```bash
git clone https://github.com/Safin313-REBORN/Antibody.git
cd Antibody
cp .env.example .env
pnpm install
pnpm --filter @antibody/shared build
pnpm dev
```

- Web Client: `http://localhost:3000`
- API Server: `http://localhost:4000/api/v1`

## Verification

```bash
pnpm -r typecheck
NODE_ENV=test pnpm -r test
pnpm -r build
```
