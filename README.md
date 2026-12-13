# Devfolio

**Status:** In development

A full-stack portfolio platform with a layered **ASP.NET Core** Web API backend and a **Next.js / TypeScript** frontend.

## Stack

- **Backend:** ASP.NET Core, C#, EF Core, SQLite, Redis
- **Frontend:** Next.js (App Router), TypeScript, Tailwind CSS
- **Testing:** xUnit integration tests
- **CI/CD:** GitHub Actions (builds .NET and Next.js, runs tests against a Redis service container)
- **Local infra:** Docker Compose

## Architecture

- `backend/src/ProjectA.Api` — Web API entry point
- `backend/src/ProjectA.Core` — Domain entities and interfaces
- `backend/src/ProjectA.Infrastructure` — EF Core (SQLite), Redis
- `backend/tests/ProjectA.Api.Tests` — xUnit integration tests
- `frontend/` — Next.js app (public pages, admin)
- `docker-compose.yml` — Redis for local dev
- `.github/workflows/ci.yml` — CI pipeline

## Features

- Public portfolio pages and an admin interface
- Session management via Redis (Hash)
- Rate limiting via Redis (INCR / EXPIRE)
- Layered API architecture (Api / Core / Infrastructure)
- Integration tests that run against live Redis and SQLite instances

## Local development

1. Start Redis: `docker-compose up -d`
2. Run the backend: `cd backend` then `dotnet run --project src/ProjectA.Api`
3. Run the frontend: `cd frontend` then `npm install` and `npm run dev`

## Running tests

`cd backend` then `dotnet test` (Redis must be running locally).

## CI

The GitHub Actions workflow builds the .NET backend, builds the Next.js frontend, and runs the xUnit test suite against a Redis service container.

## Roadmap

- [ ] Deploy backend to Azure App Service
- [ ] Deploy frontend to Vercel
- [ ] Add hosted Redis (Upstash) for production
- [ ] Add screenshots and live demo links
