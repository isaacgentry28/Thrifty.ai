# Nashville vintage finder

A mobile web app that helps people find vintage and thrift stores in the Nashville area. The product is trustworthy store labels: true thrift, bins, curated vintage, resale, consignment, antique mall, rag house. The name is undecided, so use `VintageFinder` as the code name and keep the display name in one config value.

Read `SPEC.md` before planning or writing code.

## Stack

- API: ASP.NET Core on the current .NET LTS, with EF Core
- Database: PostgreSQL with PostGIS
- Web: React, TypeScript and Vite, designed for phones first
- Map: MapLibre GL, with the tile style URL in config
- Local development: Docker Compose for the database only

## Rules that must not break

1. Public endpoints return only stores with status `Verified`. Unverified stores appear only in development, behind an explicit setting that defaults to off.
2. The AI turns a prompt into filters. It never names, describes or invents a store. Every store shown comes from the database.
3. Do not store Google Places content. Google place IDs are the only exception. Store data comes from the spreadsheet, visits and store owners.
4. Every store and event belongs to a city market. Do not hardcode Nashville outside seed data and config.
5. Paid or featured placements are always labeled as such.
6. Secrets stay out of the repo. Use user secrets locally and environment variables when hosted.

## How to work

- Build one milestone from `SPEC.md` at a time. Stop at the end of each one and show how to run it.
- Prefer simple, boring code. No Kubernetes, microservices, message queues or CQRS.
- Ask before adding a dependency that is not in the stack above or named in the spec.
- Write tests for the importer, the public visibility rule and the filter logic.
- This is the owner's first React project. Explain React choices briefly when they first come up.
