# LinkedIn Data API — Documentation

**Real-time LinkedIn data for lead generation, recruiting, sales intelligence, and market research.**

This repo documents every endpoint of the **LinkedIn Data API** — 68 endpoints across 7 data domains. Each doc covers query parameters, response schemas, examples, and best practices.

> **Looking for a Proxycurl replacement?** Proxycurl shut down in 2025. This API covers the same LinkedIn data breadth — profiles, companies, jobs, posts, and ads — with one key and a consistent integration model.

> **Looking for a Proxycurl replacement?** Proxycurl shut down in 2025. This API covers the same LinkedIn data breadth — profiles, companies, jobs, posts, and ads — with one key and a consistent integration model.

👉 **[Try LinkedIn Data API on RapidAPI](https://rapidapi.com/zscraper/api/linkedin-data-api8) — free tier available**

> **Note:** This repo contains field-level documentation only. The API implementation and TypeScript types live in separate repositories.

---

## Quick Start

New to the API? Start here:

1. **[Getting Started](./docs/getting-started.md)** — subscribe, authenticate, make your first request
2. **[Use Case Guides](./docs/use-cases/)** — solve real problems (lead enrichment, recruiting, etc.)
3. **Endpoint Reference** — the docs below, organized by domain

**Every endpoint needs one of these identifiers** (unless otherwise noted):
- `username` — the URL slug (e.g. `williamhgates`)
- `url` — the full LinkedIn URL (e.g. `https://www.linkedin.com/in/williamhgates`)
- `urn` — LinkedIn's unique identifier (e.g. `urn:li:fsd_profile:ACoAAA8BYqEBCGLg_vT_ca6mMEqkpp9nVffJ3hc`)

---

## Endpoint Reference

### 1) Profiles & enrichment (18 endpoints)

| Endpoint | Description |
|----------|-------------|
| [`/profile`](./docs/profile.md#profile) | Full profile — headline, location, network, badges |
| [`/profile/contact`](./docs/profile.md#profile-contact) | Contact info — email, phone, websites, messengers |
| [`/profile/network`](./docs/profile.md#profile-network) | Connection & follower counts |
| [`/profile/experiences`](./docs/profile.md#profile-experiences) | Work history — roles, companies, dates |
| [`/profile/educations`](./docs/profile.md#profile-educations) | Education history — schools, degrees |
| [`/profile/skills`](./docs/profile.md#profile-skills) | Skills and endorsements |
| [`/profile/languages`](./docs/profile.md#profile-languages) | Languages and proficiency |
| [`/profile/licenses`](./docs/profile.md#profile-licenses) | Certifications and licenses |
| [`/profile/projects`](./docs/profile.md#profile-projects) | Projects and contributions |
| [`/profile/publications`](./docs/profile.md#profile-publications) | Publications and research |
| [`/profile/patents`](./docs/profile.md#profile-patents) | Patents and IP |
| [`/profile/honors`](./docs/profile.md#profile-honors) | Honors, awards, achievements |
| [`/profile/volunteers`](./docs/profile.md#profile-volunteers) | Volunteer experience |
| [`/profile/organizations`](./docs/profile.md#profile-organizations) | Organizations and positions |
| [`/profile/courses`](./docs/profile.md#profile-courses) | Courses and certifications |
| [`/profile/test-scores`](./docs/profile.md#profile-test-scores) | Test scores (TOEFL, GRE, etc.) |
| [`/profile/additional-summary`](./docs/profile.md#profile-additional-summary) | Full additional summary in one call |
| [`/profile/save`](./docs/profile.md#profile-save) | Save profile as PDF |

### 2) Profile activity (12 endpoints)

| Endpoint | Description |
|----------|-------------|
| [`/profile/posts`](docs/profile-activity.md#profile-posts) | Posts and engagement stats |
| [`/profile/comments`](docs/profile-activity.md#profile-comments) | Comments made by a profile |
| [`/profile/reactions`](docs/profile-activity.md#profile-reactions) | Reactions given by a profile |
| [`/profile/images`](docs/profile-activity.md#profile-images) | Images shared |
| [`/profile/videos`](docs/profile-activity.md#profile-videos) | Videos shared |
| [`/profile/documents`](docs/profile-activity.md#profile-documents) | Documents (PDFs) shared |
| [`/profile/given-recommendations`](docs/profile-activity.md#profile-recommendations) | Recommendations given |
| [`/profile/received-recommendations`](docs/profile-activity.md#profile-recommendations) | Recommendations received |
| [`/profile/companies`](docs/profile-activity.md#profile-companies) | Companies followed/associated |
| [`/profile/groups`](docs/profile-activity.md#profile-groups) | Groups joined |
| [`/profile/schools`](docs/profile-activity.md#profile-schools) | Schools followed/attended |
| [`/profile/newsletters`](docs/profile-activity.md#profile-newsletters) | Newsletters subscribed/published |

### 3) Company & jobs (7 endpoints)

| Endpoint | Description |
|----------|-------------|
| [`/company/profile`](docs/company.md#company-profile) | Company profile — size, industry, followers |
| [`/company/posts`](docs/company.md#company-posts) | Company posts |
| [`/company/post-comments`](docs/company.md#company-post-comments) | Comments on company posts |
| [`/company/jobs`](docs/company.md#company-jobs) | Company job listings |
| [`/company/people`](docs/company.md#company-people) | Company employees |
| [`/search/jobs`](docs/job.md#search-jobs) | Search job listings |
| [`/job/detail`](docs/job.md#job-detail) | Full job details |

### 4) Posts, groups & content (9 endpoints)

| Endpoint | Description |
|----------|-------------|
| [`/search/posts`](docs/post.md#search-posts) | Search posts |
| [`/post/detail`](docs/post.md#post-detail) | Full post details |
| [`/post/comments`](docs/post.md#post-comments) | Post comments with replies |
| [`/post/comments/replies`](docs/post.md#post-comments-replies) | Replies to a comment |
| [`/post/reactions`](docs/post.md#post-reactions) | Post reactions by type |
| [`/post/reposts`](docs/post.md#post-reposts) | Post reposts |
| [`/search/groups`](docs/group.md#search-groups) | Search groups |
| [`/group/info`](docs/group.md#group-info) | Group info — rules, members, owners |
| [`/group/posts`](docs/group.md#group-posts) | Group posts |

### 5) Search (7 endpoints)

| Endpoint | Description |
|----------|-------------|
| [`/search/people`](docs/search.md#search-people) | Search profiles |
| [`/search/companies`](docs/search.md#search-companies) | Search companies |
| [`/search/products`](docs/search.md#search-products) | Search products |
| [`/search/services`](docs/search.md#search-services) | Search services |
| [`/search/courses`](docs/search.md#search-courses) | Search courses |
| [`/search/events`](docs/search.md#search-events) | Search events |
| [`/search/schools`](docs/search.md#search-schools) | Search schools |

### 6) Metadata filters (13 endpoints)

| Endpoint | Description |
|----------|-------------|
| [`/search/metadata/location`](docs/search-metadata.md) | Location values |
| [`/search/metadata/industry`](docs/search-metadata.md) | Industry values |
| [`/search/metadata/job-function`](docs/search-metadata.md) | Job function values |
| [`/search/metadata/skill`](docs/search-metadata.md) | Skill values |
| [`/search/metadata/degree`](docs/search-metadata.md) | Degree values |
| [`/search/metadata/credential`](docs/search-metadata.md) | Credential values |
| [`/search/metadata/field-of-study`](docs/search-metadata.md) | Field of study values |
| [`/search/metadata/service-category`](docs/search-metadata.md) | Service category values |
| [`/search/metadata/product-category`](docs/search-metadata.md) | Product category values |
| [`/search/metadata/organization-product`](docs/search-metadata.md) | Organization product values |
| [`/search/metadata/gender`](docs/search-metadata.md) | Gender values |
| [`/search/metadata/race`](docs/search-metadata.md) | Race values |
| [`/search/metadata/sexual-orientation`](docs/search-metadata.md) | Sexual orientation values |

### 7) Ad library (2 endpoints)

| Endpoint | Description |
|----------|-------------|
| [`/ad-library/search`](docs/ad-library.md#ad-library-search) | Search ads |
| [`/ad-library/detail`](docs/ad-library.md#ad-library-detail) | Ad details |

---

## Use Case Guides

- **[Lead Enrichment](./docs/use-cases/lead-enrichment.md)** — enrich CRM records with LinkedIn data
- **[Recruiting & Sourcing](./docs/use-cases/recruiting.md)** — find and evaluate candidates
- **[Sales Intelligence](./docs/use-cases/sales-intel.md)** — research accounts and decision-makers
- **[Market Research](./docs/use-cases/market-research.md)** — analyze industries and competitors

Each guide shows which endpoints to combine, required vs optional fields, example request flows, and common integration patterns.

---

## Common Patterns

- **Provide one identifier** — `username`, `url`, or `urn`. The API accepts any one.
- **Cache image URLs** — image URLs expire; re-fetch for fresh URLs.
- **Handle missing fields** — LinkedIn data varies by privacy settings. Only fields marked **Core** are always present.
- **Paginate** — list endpoints use `page`, `limit`, `paginationToken`, and `cursor`.

---

## Contributing

Improvements and corrections are welcome:

1. Open an Issue to discuss significant changes
2. Keep additions aligned with the existing structure
3. Include example payloads for new fields

---

## License

Documentation provided as-is for use with the LinkedIn Data API.
