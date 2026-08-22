# Ad Library

The LinkedIn Data API provides **2 ad library endpoints** — searching ads and fetching ad details — for ad intelligence and competitor research.

---

## `GET /ad-library/search`

Search LinkedIn Ad Library by keyword, advertiser, or country to research competitors' ad campaigns and creative.

**Query Parameters**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `keywords` | string | optional | Free-text search keywords |
| `advertiser` | string | optional | Advertiser name |
| `country` | string | optional | Country slug (e.g. `united-states`, `vietnam`) |
| `date` | string | optional | Date filter |
| `paginationToken` | string | optional | Opaque pagination token |

> **Note:** Ad library search uses a single `paginationToken` (no shared `page`/`limit`/`cursor`).

**Example Response**

```json
{
  "data": [
    {
      "id": "ad123",
      "url": "https://www.linkedin.com/ad-library/detail/...",
      "advertiser": "Acme Corp",
      "content": "We're hiring!",
      "image": "https://media.licdn.com/..."
    }
  ],
  "pagination": { "paginationToken": "next-token", "hasMore": true, "limit": 10 }
}
```

---

## `GET /ad-library/detail`

Get full details of an ad or creative — advertiser, publisher, and messaging — to study competitor ad strategy.

**Query Parameters**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `id` | string | required | The ID of the LinkedIn ad |

**Example Response**

```json
{
  "id": "ad123",
  "content": "We're hiring engineers!",
  "url": "https://www.linkedin.com/ad-library/detail/ad123",
  "image": "https://media.licdn.com/...",
  "advertiser": { "name": "Acme Corp", "url": "https://www.linkedin.com/company/acmecorp" },
  "publisher": { "name": "Acme Corp", "url": "https://www.linkedin.com/company/acmecorp" },
  "type": "EMPLOYMENT",
  "paidForBy": "Acme Corp"
}
```

---

## Best Practices

1. **Search then detail** — use `/ad-library/search` to find ads, then `/ad-library/detail` with the `id`.
2. **Country targeting** — use country slugs to research regional ad campaigns.
3. **Track competitors** — monitor advertisers' messaging over time to reverse-engineer strategy.
