<div align="center">

# 👥 Vector Core Team

### A team website with an admin area, built to practise a full SDLC.

![Next.js](https://img.shields.io/badge/Next.js-15-000000?logo=nextdotjs&logoColor=white)
![React](https://img.shields.io/badge/React-19-149ECA?logo=react&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-HTTP_API-339933?logo=nodedotjs&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-strict-3178C6?logo=typescript&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?logo=docker&logoColor=white)

</div>

---

## 📖 About

A small full-stack website that introduces a four-person product team (Product Manager, Business Analyst, Front-end and Back-end engineer), shows the team's featured projects and takes contact requests. An admin page lets the owner edit member profiles and read incoming messages.

The point of the project was the process more than the site: requirements and user stories first, then the architecture, a GitHub Project board (12 of 12 issues done), separate back end and front end, and an automated quality gate for each.

## ✨ What it does

- **Public site (`/`):** team overview, members filtered by role (PM, BA, FE, BE) with a detail modal, featured projects loaded from the API, and a validated contact form, with loading skeletons and retry on errors.
- **Admin (`/admin`):** password sign-in with a signed `HttpOnly` cookie, edit member profiles, read contact messages.

## 🧰 Tech stack

| Part | Tools |
|---|---|
| Front end (`FE/`) | Next.js 15, React 19, TypeScript, Tailwind CSS, Zod |
| Back end (`BE/`) | Plain Node.js `http` server, TypeScript, Zod, JSON files as storage |
| Quality and delivery | Vitest, React Testing Library, GitHub Actions (one job per side), Docker Compose |

## 🚀 Run it

```bash
git clone https://github.com/VectorNguyen/vector-core-team.git
cd vector-core-team
npm ci
npm run dev:be     # API on http://localhost:4000
npm run dev:fe     # site on http://localhost:3000 (second terminal)
# or: docker compose up --build
```

Admin page: `http://localhost:3000/admin` (local password `TeamAdmin2026!`, set `ADMIN_PASSWORD` to change it).

```bash
npm run typecheck && npm test && npm run build
```

## 📚 What I learned

- Turning requirements and user stories into an architecture and a set of small issues
- Keeping the front end and back end separate, with a shared contract validated by Zod on both sides
- Protecting an admin area with a signed `HttpOnly` cookie instead of storing tokens in the browser
- Running a separate CI quality gate for each part of a monorepo

Docs: [SRS](docs/product/srs-team-website.md) · [User stories](docs/product/user-story-team-website.md) · [Architecture](docs/architecture/team-website.md) · [Project board](https://github.com/users/VectorNguyen/projects/2)

---

<div align="center">
Built by <a href="https://github.com/VectorNguyen">Thắng Nguyễn</a> · 2026
</div>
