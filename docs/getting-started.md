# Getting Started

This guide covers the essentials to start using the **LinkedIn Data API**.

👉 **[Subscribe on RapidAPI](https://rapidapi.com/zscraper/api/linkedin-data-api8)** → grab your API key → call any endpoint. Free tier available.

---

## What is this API?

A real-time LinkedIn data API with **68 endpoints** across 7 domains: profiles, profile activity, companies & jobs, posts & groups, search, metadata filters, and ad library.

Built for:
- **Lead enrichment** — add professional context to CRM records
- **Recruiting** — search, evaluate, and track candidates
- **Sales intelligence** — research accounts and decision-makers
- **Market research** — analyze hiring trends and industries

> **This is not a generic web scraper.** It's a purpose-built data layer with no cookies, proxies, or anti-bot bypass to manage.

---

## Authentication

Authenticate with your **RapidAPI key** via the `x-rapidapi-key` header.

```
x-rapidapi-key: YOUR-RAPIDAPI-KEY
x-rapidapi-host: YOUR-API-HOST.p.rapidapi.com
```

> Replace `YOUR-RAPIDAPI-KEY` and `YOUR-API-HOST` with your values from the RapidAPI dashboard.

---

## Making your first request

### 1. Get a profile by username

```bash
GET /profile?username=williamhgates
```

**Response** includes:
- Name, headline, location
- Network stats (connections, followers)
- Privacy-dependent fields (birthday, contact info)

See **[profile.md](./profile.md)** for full field details.

### 2. Get work history

```bash
GET /profile/experiences?username=williamhgates
```

**Response** includes:
- Full work experience (company, title, duration)
- Employment type, location, skills

See **[profile.md](./profile.md)**.

### 3. Search for people

```bash
GET /search/people?keywords=software%20engineer&location=San%20Francisco
```

**Response** includes:
- Matching profiles (name, headline, avatar)
- Pagination tokens for next page

See **[search.md](./search.md)** for all filters.

---

## Identifiers

Most endpoints accept **one identifier** — you can use whichever you have:

- **`username`** — URL slug (e.g. `williamhgates`)
- **`url`** — full LinkedIn URL (e.g. `https://www.linkedin.com/in/williamhgates`)
- **`urn`** — LinkedIn's unique identifier (e.g. `urn:li:fsd_profile:ACoAAA8BYqEKSGLg_via6WMEqkpp9nVffJ3S`)

Company endpoints additionally accept `companyId` and `username` (universalName).

---

## Error Handling

The API returns standard HTTP status codes:

- **200** – Success
- **400** – Bad request (check query parameters)
- **401** – Unauthorized (check API key)
- **404** – Resource not found (profile may not exist or be private)
- **429** – Rate limit exceeded (respect `Retry-After` header)
- **500** – Server error (retry with exponential backoff)

---

## Next Steps

- **[Use Case Guides](./use-cases/)** — see how to combine endpoints for real workflows
- **[Endpoint Reference](./)** — detailed docs for each domain
- **[Proxycurl replacement?](https://rapidapi.com/zscraper/api/linkedin-data-api8)** — subscribe and migrate without rebuilding your pipeline

---

## Need Help?

- **Documentation issues** — open an Issue in this repo
- **API issues** — contact support via the RapidAPI listing
