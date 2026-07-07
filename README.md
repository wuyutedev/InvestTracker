# InvestTracker

A REST API for tracking dollar-cost averaging (DCA) investments —
monthly contributions, cost basis, and returns.

> I invest in Taiwan index ETFs (0050 / 006208) every month.
> Spreadsheets got old, so I'm building the tool I actually use —
> and using it to level up from ASP.NET WebForms to a modern,
> cloud-native .NET stack. Building in public.

## Planned features

- **Assets** — the ETFs / stocks you invest in
- **Plans** — recurring monthly contribution plans (amount, debit day)
- **Contributions** — record each buy: date, price, units
- **Portfolio summary** — total cost, market value, P/L, annualized return
- **Ask (AI)** — natural-language portfolio Q&A via LLM function calling

## Tech stack

| Layer | Choice | Why |
|-------|--------|-----|
| API | ASP.NET Core (.NET 10) | Modern, cross-platform, container-first — the natural upgrade from classic .NET |
| Database | PostgreSQL + EF Core | Money data is relational (ACID); also proving my SQL isn't tied to one vendor |
| Auth | JWT | Stateless auth for APIs |
| Tests | xUnit | Unit + integration |
| Infra | Docker + docker-compose | Reproducible dev & deploy |
| CI/CD | GitHub Actions | Test + deploy on every push |
| Cloud | Railway / Render / Fly.io | A public URL beats a screenshot |

## Roadmap

- [x] P0 — repo, skeleton, hello-world API *(2026-07)*
- [ ] P1 — core API + PostgreSQL *(2026-08 ~ 09)*
- [ ] P2 — Docker, cloud deploy, CI *(2026-10)*
- [ ] P3 — JWT, tests, structured logging *(2026-11)*
- [ ] P4 — docs, architecture diagram, AI endpoint *(2026-12)*

## Status

Day one. Watch this space.
