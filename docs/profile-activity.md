# Profile Activity

The **12 activity endpoints** return a profile's engagement — posts, comments, reactions, shared media, recommendations, and interests (companies, groups, schools, newsletters).

> **Every endpoint requires one identifier:** `username`, `url`, or `urn`. List endpoints also support pagination.

## Common identifiers

| Parameter | Type | Description |
|-----------|------|-------------|
| `username` | string | LinkedIn username (e.g. `williamhgates`) |
| `url` | string | Full profile URL (e.g. `https://www.linkedin.com/in/williamhgates`) |
| `urn` | string | Profile URN (e.g. `urn:li:fsd_profile:ACoAAA8BYqEKSGLg_via6WMEqkpp9nVffJ3S`) |

## Common pagination

| Parameter | Type | Description |
|-----------|------|-------------|
| `page` | integer | Page number, defaults to 1 |
| `limit` | integer | Results per page (plan-clamped) |
| `paginationToken` | string | Token from previous response for next page |
| `cursor` | string | Pagination cursor. Leave empty for first page |

---

## `GET /profile/posts`

Get a profile's posts and engagement stats to monitor their activity and content reach.

**Example Response**

```json
{
  "data": [
    {
      "id": "7155555555555555555",
      "urn": "urn:li:activity:7155555555555555555",
      "content": "Excited to announce...",
      "publishedAt": "2024-05-01T09:30:00Z",
      "postUrl": "https://www.linkedin.com/feed/update/urn:li:activity:7155555555555555555",
      "stats": { "totalReactions": 120, "totalComments": 15, "totalShares": 3 },
      "medias": [{ "width": 800, "height": 600, "url": "https://..." }]
    }
  ],
  "pagination": { "hasMore": false, "limit": 10, "page": 1 }
}
```

---

## `GET /profile/comments`

Get the comments a profile makes on posts to understand their interests and engagement style.

**Example Response**

```json
{
  "data": [
    {
      "id": "7156666666666666666",
      "urn": "urn:li:comment:(activity:7155...,7156...)",
      "content": "Great post!",
      "createdAt": "2024-05-02T08:00:00Z",
      "isEdited": false,
      "post": { "id": "7155555555555555555", "urn": "urn:li:activity:7155555555555555555", "content": "Excited to announce..." }
    }
  ],
  "pagination": { "hasMore": false, "limit": 10, "page": 1 }
}
```

---

## `GET /profile/reactions`

Get the reactions a profile gives to posts and comments to gauge their interests and activity.

**Example Response**

```json
{
  "data": [
    { "reactionType": "LIKE", "post": { "id": "7155555555555555555", "urn": "urn:li:activity:7155555555555555555" } }
  ],
  "pagination": { "hasMore": false, "limit": 10, "page": 1 }
}
```

---

## `GET /profile/images`

Get images a profile has shared to enrich your understanding of their content and activity.

**Example Response**

```json
{
  "data": [
    { "id": "7157777777777777777", "urn": "urn:li:activity:7157777777777777777", "medias": [{ "width": 1200, "height": 900, "url": "https://..." }] }
  ],
  "pagination": { "hasMore": false, "limit": 10, "page": 1 }
}
```

---

## `GET /profile/videos`

Get videos a profile has shared, with playback metadata, to see the multimedia content they post.

**Example Response**

```json
{
  "data": [
    {
      "id": "7159999999999999999",
      "url": "https://media.licdn.com/dms/video/...",
      "title": "A quick demo",
      "durationSeconds": 42,
      "createdAt": "2024-05-03T10:00:00Z",
      "thumbnail": [{ "width": 640, "height": 360, "url": "https://..." }],
      "stats": { "totalReactions": 30, "totalComments": 2 }
    }
  ],
  "pagination": { "hasMore": false, "limit": 10, "page": 1 }
}
```

---

## `GET /profile/documents`

Get documents (PDFs) a profile has shared to access their published material and resources.

**Example Response**

```json
{
  "data": [
    {
      "id": "7158888888888888888",
      "urn": "urn:li:document:7158888888888888888",
      "title": "My Slide Deck",
      "url": "https://media.licdn.com/dms/...",
      "expiredAt": "2025-01-01T00:00:00Z",
      "totalPages": 12,
      "previewImage": [{ "width": 1200, "height": 675, "imageUrls": ["https://..."] }]
    }
  ],
  "pagination": { "hasMore": false, "limit": 10, "page": 1 }
}
```

---

## `GET /profile/given-recommendations`

Get the recommendations a profile has written for others to see who they endorse and why.

**Example Response**

```json
{
  "data": [
    {
      "direction": "GIVEN",
      "actor": { "name": "Jane Smith", "headline": "PM at Acme" },
      "relation": "worked with Jane in the same group",
      "createdAt": "2023-08-01T00:00:00Z",
      "content": "John is a brilliant engineer..."
    }
  ],
  "pagination": { "hasMore": false, "limit": 10, "page": 1 }
}
```

---

## `GET /profile/received-recommendations`

Get the recommendations a profile has received to see how others vouch for their work.

**Example Response**

```json
{
  "data": [
    {
      "direction": "RECEIVED",
      "actor": { "name": "Jane Smith", "headline": "PM at Acme" },
      "relation": "worked with Jane in the same group",
      "createdAt": "2023-08-01T00:00:00Z",
      "content": "John is a brilliant engineer..."
    }
  ],
  "pagination": { "hasMore": false, "limit": 10, "page": 1 }
}
```

---

## `GET /profile/companies`

Get the companies a profile follows or is associated with to map their professional network and interests.

**Example Response**

```json
{
  "data": [
    { "id": "1234", "name": "Acme Corp", "headline": "Software Development", "followersCount": 120000, "url": "https://www.linkedin.com/company/acmecorp" }
  ],
  "pagination": { "hasMore": false, "limit": 10, "page": 1 }
}
```

---

## `GET /profile/groups`

Get the LinkedIn groups a profile belongs to for community and interest-based targeting.

**Example Response**

```json
{
  "data": [
    { "id": "67890", "name": "Software Engineers", "membersCount": 45000, "url": "https://www.linkedin.com/groups/67890" }
  ],
  "pagination": { "hasMore": false, "limit": 10, "page": 1 }
}
```

---

## `GET /profile/schools`

Get the schools a profile follows or attended to understand their education network and affiliations.

**Example Response**

```json
{
  "data": [
    { "id": "12345", "name": "Stanford University", "headline": "Higher Education", "url": "https://www.linkedin.com/school/stanford-university" }
  ],
  "pagination": { "hasMore": false, "limit": 10, "page": 1 }
}
```

---

## `GET /profile/newsletters`

Get the newsletters a profile subscribes to or publishes to understand their information sources and thought leadership.

**Example Response**

```json
{
  "data": [
    {
      "title": "The Tech Weekly",
      "description": "A weekly digest of engineering news",
      "frequency": "Weekly",
      "url": "https://www.linkedin.com/newsletters/12345",
      "publisherName": "John Doe"
    }
  ],
  "pagination": { "hasMore": false, "limit": 10, "page": 1 }
}
```

---

## Best Practices

1. **Provide one identifier** — `username`, `url`, or `urn`.
2. **Paginate** — use `page`/`limit` or the `paginationToken`/`cursor` returned.
3. **Handle empty data** — profiles may have no posts, comments, or reactions. Handle empty `data` arrays.
4. **Reactions & comments** — often sparse; combine multiple endpoints for a full activity picture.
