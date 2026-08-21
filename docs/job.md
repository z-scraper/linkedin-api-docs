# Jobs

The LinkedIn Data API provides **2 job endpoints** — searching job listings and fetching full job details.

---

## `GET /search/jobs`

Search LinkedIn job listings by title, company, or location to monitor hiring and find opportunities at scale.

**Query Parameters**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `keywords` | string | optional | Free-text search keywords |
| `sortBy` | string | optional | `recent` \| `relevance` |
| `datePosted` | string | optional | `anytime` \| `past-24-hours` \| `past-week` \| `past-month` |
| `experienceLevels` | string[] | optional | `internship` \| `entry-level` \| `associate` \| `mid-senior-level` \| `director` \| `executive` |
| `companies` | string[] | optional | Company names |
| `jobTypes` | string[] | optional | `full-time` \| `contract` \| `part-time` \| `temporary` \| `internship` \| `volunteer` \| `other` |
| `remoteStatus` | string[] | optional | `on-site` \| `remote` \| `hybrid` |
| `isEasyApply` | boolean | optional | Easy-apply filter |
| `isVerified` | boolean | optional | Verified-company filter |
| `locations` | string[] | optional | Location names |
| `industries` | string[] | optional | Industry names |
| `jobFunctions` | string[] | optional | Job function names |
| `titles` | string[] | optional | Job titles |
| `benefits` | string[] | optional | Benefits (e.g. `medical-insurance`) |
| `commitments` | string[] | optional | Commitments (e.g. `career-growth-and-learning`) |
| `page` | integer | optional | Page number, defaults to 1 |
| `limit` | integer | optional | Results per page (plan-clamped) |
| `paginationToken` | string | optional | Next-page token |
| `cursor` | string | optional | Pagination cursor |

**Example Response**

```json
{
  "data": [
    {
      "id": "4000000",
      "urn": "urn:li:fsd_job:4000000",
      "title": "Senior Go Engineer",
      "url": "https://www.linkedin.com/jobs/view/4000000",
      "company": { "name": "Acme Corp", "id": "1234", "urn": "urn:li:company:1234" },
      "location": "San Francisco, CA",
      "workplaceType": "Hybrid",
      "createdAt": "2024-06-01T00:00:00Z",
      "isPromoted": true,
      "isEasyApply": false,
      "isVerified": true
    }
  ],
  "pagination": { "hasMore": false, "limit": 10, "page": 1 }
}
```

---

## `GET /job/detail`

Get full details of a job — description, requirements, salary, and company — to evaluate a role or opportunity.

**Query Parameters** — provide **exactly one**:

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `urn` | string | one of | Job URN (e.g. `urn:li:fsd_job:4000000`) |
| `id` | string | one of | Numeric job ID |

**Example Response**

```json
{
  "id": "4000000",
  "urn": "urn:li:fsd_job:4000000",
  "title": "Senior Go Engineer",
  "description": "We are looking for...",
  "company": { "name": "Acme Corp", "logo": [], "id": "1234", "urn": "urn:li:company:1234" },
  "createdAt": "2024-06-01T00:00:00Z",
  "listedAt": "2024-06-01T00:00:00Z",
  "location": "San Francisco, CA",
  "employmentType": "FULL_TIME",
  "workplaceType": "Hybrid",
  "salary": { "max": 250000, "min": 180000, "code": "USD", "period": "YEARLY" },
  "totalViews": 1200,
  "totalApplies": 80,
  "industries": "Software Development",
  "jobFunctions": "Engineering",
  "isRemote": false,
  "benefits": ["Medical Insurance", "401(k) Plan"],
  "skills": ["Go", "Kubernetes"]
}
```

---

## Best Practices

1. **Search then detail** — use `/search/jobs` to find listings, then `/job/detail` with the `id` or `urn` for full info.
2. **Salary data** — `salary` is optional and only present when the employer discloses it.
3. **Pagination** — search results are paginated; use `paginationToken`/`cursor` to page through.
4. **`isVerified`** — filter by verified companies for higher-quality listings.
