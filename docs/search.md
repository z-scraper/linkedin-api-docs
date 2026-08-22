# Search

The LinkedIn Data API provides **7 search endpoints** — people, companies, products, services, courses, events, and schools.

All search endpoints share a common structure: keyword search + filters + pagination.

## Common pagination

| Parameter | Type | Description |
|-----------|------|-------------|
| `page` | integer | Page number, defaults to 1 |
| `limit` | integer | Results per page (plan-clamped) |
| `paginationToken` | string | Token from previous response for next page |
| `cursor` | string | Pagination cursor. Leave empty for first page |

---

## `GET /search/people`

Search LinkedIn profiles with powerful filters to discover prospects, candidates, or ICP-fit accounts.

**Query Parameters**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `keywords` | string | optional | Free-text search keywords |
| `location` | string[] | optional | Location names |
| `firstName` | string | optional | Prospect's first name |
| `lastName` | string | optional | Prospect's last name |
| `title` | string | optional | Job title |
| `company` | string | optional | Company name |
| `school` | string | optional | School name |
| `currentCompanies` | string[] | optional | Current company names |
| `industries` | string[] | optional | Industry names |
| `schoolFilters` | string[] | optional | School names |
| `passCompanies` | string[] | optional | Companies to exclude |
| `services` | string[] | optional | Service names |
| `languages` | string[] | optional | `en` \| `es` \| `fr` \| `pt` \| `other` |
| `isOpenToVolunteer` | boolean | optional | Open-to-volunteer filter |
| `page` | integer | optional | Page number |
| `limit` | integer | optional | Results per page |
| `paginationToken` | string | optional | Next-page token |
| `cursor` | string | optional | Pagination cursor |

**Example Response**

```json
{
  "data": [
    {
      "id": "abc123",
      "urn": "urn:li:person:abc123",
      "name": "John Doe",
      "headline": "Senior SWE",
      "location": "San Francisco Bay Area",
      "url": "https://www.linkedin.com/in/johndoe"
    }
  ],
  "pagination": { "hasMore": false, "limit": 10, "page": 1 }
}
```

---

## `GET /search/companies`

Search LinkedIn companies by name, industry, location, or size to build targeted account lists.

**Query Parameters**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `keywords` | string | optional | Free-text search keywords |
| `industries` | string[] | optional | Industry names |
| `locations` | string[] | optional | Location names |
| `companySizes` | string[] | optional | `1-10-employees` \| `11-50-employees` \| `51-200-employees` \| ... |
| `page` | integer | optional | Page number |
| `limit` | integer | optional | Results per page |
| `paginationToken` | string | optional | Next-page token |
| `cursor` | string | optional | Pagination cursor |

---

## `GET /search/products`

Search LinkedIn products and services by keyword or company to research offerings and competitors.

**Query Parameters**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `keywords` | string | optional | Free-text search keywords |
| `productCategories` | string[] | optional | Product category names |
| `productCompanies` | string[] | optional | Companies offering the products |
| `page` | integer | optional | Page number |
| `limit` | integer | optional | Results per page |

---

## `GET /search/services`

Search LinkedIn service providers by keyword, location, or category to find vendors and partners.

**Query Parameters**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `keywords` | string | optional | Free-text search keywords |
| `languages` | string[] | optional | Language codes |
| `serviceCategories` | string[] | optional | Service category names |
| `locations` | string[] | optional | Location names |
| `page` | integer | optional | Page number |
| `limit` | integer | optional | Results per page |

---

## `GET /search/courses`

Search LinkedIn Learning courses by keyword, level, or topic to find relevant training content.

**Query Parameters**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `keywords` | string | optional | Free-text search keywords |
| `level` | string[] | optional | `beginner` \| `intermediate` \| `advanced` |
| `timeToComplete` | string[] | optional | `under-10-mins` \| `10-30-mins` \| `30-60-mins` \| `1-3-hours` \| `3-plus-hours` |
| `software` | string[] | optional | `mac-os` \| `windows` \| `linux` \| `android` \| `ios-sdk` |
| `subjectTopic` | string[] | optional | Course topics |
| `page` | integer | optional | Page number |
| `limit` | integer | optional | Results per page |

---

## `GET /search/events`

Search LinkedIn events by keyword or location to find networking and industry opportunities.

**Query Parameters**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `keywords` | string | optional | Free-text search keywords |
| `location` | string | optional | Location |
| `page` | integer | optional | Page number |
| `limit` | integer | optional | Results per page |

---

## `GET /search/schools`

Search LinkedIn schools and universities by name or keyword for education-based targeting and research.

**Query Parameters**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `keywords` | string | optional | Free-text search keywords |
| `page` | integer | optional | Page number |
| `limit` | integer | optional | Results per page |

---

## Best Practices

1. **People search is the workhorse** — use filters (title, company, industry, location) to narrow to ICP.
2. **Metadata filters** — use the `/search/metadata/*` endpoints to get valid filter values first.
3. **Exclude companies** — `passCompanies` lets you remove irrelevant employers.
4. **Pagination** — all search endpoints support `paginationToken`/`cursor` for deep pagination.
