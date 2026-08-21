# Posts, Groups & Content

The LinkedIn Data API provides **9 content endpoints** — searching posts, fetching post details, comments, reactions, reposts, and group content.

## Post identifiers

Post endpoints accept **one of several identifiers** depending on the endpoint:

| Parameter | Type | Description |
|-----------|------|-------------|
| `slug` | string | URL slug from the LinkedIn post URL |
| `urn` | string | Post URN (e.g. `urn:li:activity:7155555555555555555`) |
| `id` | string | Numeric post ID |
| `shareUrn` | string | Share URN (e.g. `urn:li:share:7155555555555555555`) |

---

## `GET /search/posts`

Search LinkedIn posts by keyword or author to track topics, trends, and conversations relevant to your market.

**Query Parameters**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `keywords` | string | optional | Free-text search keywords |
| `sortBy` | string | optional | `latest` \| `top_match` |
| `datePosted` | string | optional | `past-24-hours` \| `past-week` \| `past-month` |
| `postType` | string | optional | `collaborative_articles` \| `videos` \| `images` \| `job_post` \| `live_video` \| `documents` |
| `authorIndustries` | string[] | optional | Author industry names |
| `authorKeywords` | string | optional | Author keyword filter |
| `authorCompanies` | string[] | optional | Author company names |
| `page` | integer | optional | Page number |
| `limit` | integer | optional | Results per page |
| `paginationToken` | string | optional | Next-page token |
| `cursor` | string | optional | Pagination cursor |

---

## `GET /post/detail`

Get full details of a post — content, author, and engagement — to analyze a specific piece of content.

**Query Parameters** — one of `slug`, `urn`, `id`.

**Example Response**

```json
{
  "id": "7155555555555555555",
  "urn": "urn:li:activity:7155555555555555555",
  "content": "Excited to announce...",
  "publishedAt": "2024-05-01T09:30:00Z",
  "author": { "name": "John Doe", "headline": "Senior SWE" },
  "stats": { "totalReactions": 120, "totalComments": 15, "totalShares": 3 },
  "sharePost": { "id": "7150000000000000000", "urn": "urn:li:activity:7150000000000000000" },
  "medias": [{ "width": 800, "height": 600, "url": "https://..." }],
  "poll": { "question": "Go or Rust?", "options": [{ "text": "Go", "voteCount": 80 }], "totalVotes": 100 },
  "video": { "urn": "urn:li:video:7159999999999999999", "durationSeconds": 42 }
}
```

---

## `GET /post/comments`

Get comments on a post, with sorting and nested replies, to understand the discussion and engagement.

**Query Parameters**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `slug` | string | one of | Post slug |
| `urn` | string | one of | Post URN |
| `id` | string | one of | Numeric post ID |
| `numberReplies` | integer | optional | Replies per comment (default 1) |
| `sortOrder` | string | optional | `relevance` \| `recent` |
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
      "creator": { "name": "John Doe" },
      "totalReplies": 2,
      "replies": { "data": [], "pagination": { "hasMore": false } }
    }
  ],
  "pagination": { "hasMore": false, "limit": 10, "page": 1 }
}
```

---

## `GET /post/comments/replies`

Get replies to a specific comment to trace full conversations and engagement on a post.

**Query Parameters**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `urn` | string | required | Comment URN (nested format `urn:li:fsd_comment:(…)`) |
| `cursor` | string | optional | Pagination cursor |

**Example Response**

```json
[
  {
    "urn": "urn:li:comment:(activity:7155...,7157...)",
    "content": "Thanks!",
    "createdAt": "2024-05-02T09:00:00Z",
    "creator": { "name": "Jane Smith" },
    "totalReplies": 0
  }
]
```

---

## `GET /post/reactions`

Get reactions on a post, filterable by type, to measure its impact and audience response.

**Query Parameters**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `slug` | string | one of | Post slug |
| `urn` | string | one of | Post URN |
| `id` | string | one of | Numeric post ID |
| `shareUrn` | string | one of | Share URN |
| `reactionType` | string | optional | `LIKE` \| `CELEBRATE` \| `SUPPORT` \| `LOVE` \| `INSIGHTFUL` \| `FUNNY` |
| `page` | integer | optional | Page number |
| `limit` | integer | optional | Results per page |

---

## `GET /post/reposts`

Get reposts of a post to track how far and wide content spreads across the network.

**Query Parameters** — one of `shareUrn`, `slug` + pagination.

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

---

## `GET /group/info`

Get a group's info — rules, members, and owners — to evaluate a community before joining or targeting it.

**Query Parameters** — **exactly one** of `urn`, `id`:

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `urn` | string | one of | Group URN (e.g. `urn:li:group:67890`) |
| `id` | string | one of | Numeric group ID |

---

## `GET /group/posts`

Get posts published in a group to monitor community discussions and engagement.

**Query Parameters** — **exactly one** of `urn`, `id` + pagination.

---

## Best Practices

1. **Post identifiers** — use `slug` from URLs for readability, `urn`/`id` for API operations.
2. **Nested replies** — `/post/comments/replies` accepts a composite comment URN.
3. **Reactions types** — filter by `reactionType` to understand engagement breakdown (LIKE vs CELEBRATE vs LOVE).
4. **Group identifiers** — `urn`/`id` are mutually exclusive; provide exactly one.
