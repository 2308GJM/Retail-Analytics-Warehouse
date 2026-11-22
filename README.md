# Mzansi Mart Sales Analytics Warehouse

An end-to-end SQL ETL project: messy retail CSVs in, a clean star-schema
warehouse out, with user stories, UAT evidence and a data story for the business.

## The problem
Mzansi Mart's operations team can't tell which products and regions make
money, or how much profit is lost to returns. Sales data lives in
inconsistent CSV exports. Full brief: [docs/business-brief.md](docs/business-brief.md)

## What I built
_To be completed as the project progresses._

## Tech stack
PostgreSQL, SQL (CTEs, window functions), Docker Compose, GitHub Actions

## Getting started
1. Copy `.env.example` to `.env` and set a password
2. Run `docker compose up -d`
3. Check health with `docker compose ps` (status should be `healthy`)
4. Connect with any SQL client using the values in `.env`
5. Schemas `staging`, `warehouse` and `reporting` are created automatically

If port 5432 is in use, change `POSTGRES_PORT` in `.env`.

## Project status
- [ ] Business brief and user stories
- [ ] Source data generated
- [ ] Staging layer
- [ ] Star schema
- [ ] Data quality tests
- [ ] UAT results
- [ ] Data story

## Key findings
_Coming soon._