# Groups

The LinkedIn Data API provides **group endpoints** — searching groups, fetching group info, and listing group posts.

## Group identifiers

Group detail endpoints accept **exactly one** of:

| Parameter | Type | Description |
|-----------|------|-------------|
| `urn` | string | Group URN (e.g. `urn:li:group:67890`) |
| `id` | string | Numeric group ID |

---

## `GET /search/groups`

Search LinkedIn groups by name or keyword to find communities relevant to your audience or market.

**Query Parameters**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `keywords` | string | optional | Free-text search keywords |
| `page` | integer | optional | Page number |
| `limit` | integer | optional | Results per page |
| `paginationToken` | string | optional | Next-page token |
| `cursor` | string | optional | Pagination cursor |

**Example Response**

```json
{
  "data": [
    { "id": "67890", "urn": "urn:li:fs_group:67890", "name": "Software Engineers", "membersCount": 45000, "url": "https://www.linkedin.com/groups/67890" }
  ],
  "pagination": { "hasMore": false, "limit": 10, "page": 1 }
}
```

---

## `GET /group/info`

Get a group's info — rules, members, and owners — to evaluate a community before joining or targeting it.

**Query Parameters** — exactly one of `urn`, `id`.

**Example Response**

```json
{
  "id": "67890",
  "urn": "urn:li:fs_group:67890",
  "name": "Software Engineers",
  "headline": "Tech community",
  "membersCount": 45000,
  "url": "https://www.linkedin.com/groups/67890"
}
```

---

## `GET /group/posts`

Get posts published in a group to monitor community discussions and engagement.

**Query Parameters** — exactly one of `urn`, `id` + pagination.

**Example Response**

```json
{
  "data": [
    {
      "id": "7155555555555555555",
      "urn": "urn:li:activity:7155555555555555555",
      "content": "Excited to announce...",
      "author": { "name": "John Doe" },
      "stats": { "totalReactions": 120, "totalComments": 15 }
    }
  ],
  "pagination": { "hasMore": false, "limit": 10, "page": 1 }
}
```

---

## Best Practices

1. **Group identifiers** — `urn` and `id` are mutually exclusive; provide exactly one.
2. **Search first** — use `/search/groups` to find communities, then `/group/info` for details.
3. **Group posts** — combine with `/post/detail` to enrich individual posts.
