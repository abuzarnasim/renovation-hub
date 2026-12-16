# Roadmap: portfolio

**Goal:** A full stack portfolio with an AI chat about me. Finish this **before** renovation-hub.

**Branches:** `main` = README only, `v1-static` = old HTML site, `code-abuzar` = new code.

## Phase 1: Backend (after PostgreSQL + Spring Boot basics)
- [ ] design schema: projects, skills, experience, messages
- [ ] Flyway migrations
- [ ] entities and repositories
- [ ] REST API: `/api/projects`, `/api/skills`, `/api/experience`
- [ ] validation and exception handling
- [ ] unit and API tests

## Phase 2: Frontend (after React basics)
- [ ] pages: Home, About, Projects, Skills, Contact
- [ ] fetch data from the API
- [ ] responsive design
- [ ] contact form saves messages

## Phase 3: Admin
- [ ] JWT login
- [ ] admin page to add and edit projects
- [ ] protected routes and endpoints

## Phase 4: Agentic AI
- [ ] RAG over resume and project descriptions
- [ ] chat widget "Ask AI about me"
- [ ] tool: fetch latest GitHub repos
- [ ] tool: save a visitor message
- [ ] recruiter mode: paste a job description, get matches

## Phase 5: Ship it
- [ ] Docker Compose
- [ ] GitHub Actions CI
- [ ] deploy: React (Vercel or Netlify), Spring Boot (Render or Railway), Postgres (Neon)
- [ ] README with screenshots, architecture diagram and live link
- [ ] pin repo on GitHub profile