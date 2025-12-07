# LinkedIn API – Field Documentation

This repository contains **Markdown documentation** for the response fields returned by my LinkedIn API.

The goal is to provide a single, easy-to-browse place where you can see:

- Which fields are available in each endpoint
- Which fields are commonly present vs optional / best-effort
- How nested objects are structured
- Example JSON payloads for each resource

> Note: This repo only contains documentation (Markdown files).  
> The actual API implementation and TypeScript types live in separate code repositories.

---

## Docs index

Each document focuses on one part of the LinkedIn API.

### Profiles & people

- [`docs/profile.md`](./docs/profile.md) – core profile / people information
- [`docs/profile-activity.md`](./docs/profile-activity.md) – profile activity / feed items
- [`docs/profile-enrichment.md`](./docs/profile-enrichment.md) – enriched profile data for lead gen / enrichment use cases
- [`docs/profile-interests.md`](./docs/profile-interests.md) – interests, followed companies, influencers, etc.
- [`docs/profile-relationships.md`](./docs/profile-relationships.md) – relationships between profiles

### Companies & organizations

- [`docs/company.md`](./docs/company.md) – company profiles and related data
- [`docs/group.md`](./docs/group.md) – LinkedIn groups

### Jobs

- [`docs/job.md`](./docs/job.md) – job postings and related metadata

### Content & ads

- [`docs/post.md`](./docs/post.md) – posts, comments, reactions, and media
- [`docs/ad-library.md`](./docs/ad-library.md) – ad library entities

### Search

- [`docs/search.md`](./docs/search.md) – search result items (people, companies, jobs, etc.)
- [`docs/search-metadata.md`](./docs/search-metadata.md) – metadata returned by search endpoints

---

## How to use these docs

1. Identify which endpoint or resource you are using (profiles, jobs, companies, posts, search, etc.).
2. Open the matching document from the index above.
3. Use the field descriptions and example payloads to:
   - Design your own DTOs / types (TypeScript, Go, etc.)
   - Decide which fields can be treated as required vs optional
   - Understand what data you can expect in real responses

Treat any field that is not explicitly marked as **core/always present** as optional in your own code.

---

## Keeping the docs in sync

These documents are kept in sync with the production API and internal type definitions.

When the API changes:

- The corresponding `docs/*.md` file should be updated with:
  - New or removed fields
  - Updated notes on optionality
  - Updated example JSON payloads

If you notice a mismatch between the docs and the real API responses, please open an Issue with:

- The endpoint you called
- A redacted example response
- A brief note about what is different from the docs

This helps keep the field-level documentation accurate for everyone.
