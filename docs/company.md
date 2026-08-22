# Company & Jobs

The **7 company/jobs endpoints** return company profiles, their content, employees, and job listings.

## Company identifiers

Company endpoints accept **one of four identifiers**:

| Parameter | Type | Description |
|-----------|------|-------------|
| `companyId` | string | Numeric company ID (e.g. `1035`) |
| `urn` | string | Company URN (e.g. `urn:li:company:1035`) |
| `username` | string | Company universalName (e.g. `microsoft`) |
| `url` | string | Company URL (e.g. `https://www.linkedin.com/company/microsoft`) |

---

## `GET /company/profile`

Get a company's full profile — size, industry, locations, and followers — to qualify accounts for outreach.

**Query Parameters** — one of `companyId`, `urn`, `username`, `url`.

**Example Response**

```json
{
  "name": "Acme Corp",
  "id": "1234",
  "urn": "urn:li:company:1234",
  "username": "acmecorp",
  "totalEmployee": 5000,
  "totalFollowers": 120000,
  "industry": "Software Development",
  "description": "We build...",
  "isVerified": true,
  "isActive": true,
  "headquarterLocation": { "isHeadquarter": true, "country": "United States", "city": "San Francisco" },
  "areasOfExpertise": ["Enterprise Software"],
  "founded": { "month": 1, "year": 2000, "day": null },
  "affiliatedCompanies": []
}
```

---

## `GET /company/posts`

Get a company's posts and engagement to monitor their content strategy and messaging.

**Query Parameters**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `companyId` | string | one of | Numeric company ID |
| `urn` | string | one of | Company URN |
| `username` | string | one of | Company universalName |
| `url` | string | one of | Company URL |
| `filter` | string | optional | `images` \| `documents` \| `videos` \| `articles` |
| `page` | integer | optional | Page number |
| `limit` | integer | optional | Results per page |
| `paginationToken` | string | optional | Next-page token |
| `cursor` | string | optional | Pagination cursor |

**Example Response**

```json
{
  "data": [
    {
      "id": "7155555555555555555",
      "urn": "urn:li:activity:7155555555555555555",
      "content": "Excited to announce...",
      "stats": { "totalReactions": 120, "totalComments": 15, "totalShares": 3 }
    }
  ],
  "pagination": { "hasMore": false, "limit": 10, "page": 1 }
}
```

---

## `GET /company/post-comments`

Get comments on a company's posts to gauge audience sentiment and engagement.

**Query Parameters**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `postId` | string | required | Numeric post ID of the LinkedIn post |
| `page` | integer | optional | Page number |
| `limit` | integer | optional | Results per page |
| `paginationToken` | string | optional | Next-page token |
| `cursor` | string | optional | Pagination cursor |

**Example Response**

```json
{
  "data": [
    {
      "urn": "urn:li:comment:(activity:7155...,7156...)",
      "content": "Great update!",
      "createdAt": "2024-05-02T08:00:00Z",
      "creator": { "name": "John Doe", "headline": "Senior SWE" },
      "totalReplies": 2,
      "replies": { "data": [], "pagination": { "hasMore": false, "limit": 10 } }
    }
  ],
  "pagination": { "hasMore": false, "limit": 10, "page": 1 }
}
```

---

## `GET /company/jobs`

Get job listings posted by a company to track hiring demand and open roles.

**Query Parameters**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `companyId` | string | one of | Numeric company ID |
| `urn` | string | one of | Company URN |
| `username` | string | one of | Company universalName |
| `url` | string | one of | Company URL |
| `locationUrn` | string | optional | Geo URN (e.g. `urn:li:fsd_geo:90000084`) |
| `page` | integer | optional | Page number |
| `limit` | integer | optional | Results per page |
| `paginationToken` | string | optional | Next-page token |
| `cursor` | string | optional | Pagination cursor |

**Example Response**

```json
{
  "data": [
    { "urn": "urn:li:fsd_job:4000000", "id": "4000000", "title": "Senior Go Engineer", "location": "San Francisco, CA", "createdAt": "2024-06-01T00:00:00Z" }
  ],
  "pagination": { "hasMore": false, "limit": 10, "page": 1 }
}
```

---

## `GET /company/people`

Get a company's employees to map its workforce, find decision-makers, and build account lists.

**Query Parameters** — one of `companyId`, `urn`, `username`, `url` + pagination.

**Example Response**

```json
{
  "data": [
    { "id": "abc123", "name": "John Doe", "headline": "Senior SWE", "location": "San Francisco Bay Area", "url": "https://www.linkedin.com/in/johndoe" }
  ],
  "pagination": { "hasMore": false, "limit": 10, "page": 1 }
}
```

---

## Best Practices

1. **Company identifiers** — use `username` (universalName) for readability, `urn` for API operations.
2. **Employees endpoint** — returns profiles; combine with `/profile` to enrich each employee.
3. **Company jobs** — combine with `/job/detail` for full job descriptions.
4. **Handle inactive companies** — check `isActive`/`isArchived` flags.
