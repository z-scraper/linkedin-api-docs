# Post API Documentation

Access LinkedIn post details, comments, replies, reactions, and reposts for any public LinkedIn post.

> ⚠️ **Note**: Post data availability depends on post privacy settings, author preferences, and whether the post has been deleted or archived.

---

## Query Parameters

### Post Detail

| Field  | Type   | Required       | Description        | Example                                                            |
| ------ | ------ | -------------- | ------------------ | ------------------------------------------------------------------ |
| `slug` | string | One required\* | Post slug from URL | `"saidi-ahmed_javascript-arrays-ugcPost-7401904581233836033-uMRd"` |
| `urn`  | string | One required\* | Post activity URN  | `"urn:li:activity:7398351581915652096"`                            |
| `id`   | string | One required\* | Post activity ID   | `"7398351581915652096"`                                            |

\* **Exactly one** of these identifiers must be provided.

### Post Comments

| Field             | Type   | Required       | Description                                           | Example                                 |
| ----------------- | ------ | -------------- | ----------------------------------------------------- | --------------------------------------- |
| `urn`             | string | One required\* | Post activity URN                                     | `"urn:li:activity:7398351581915652096"` |
| `id`              | string | One required\* | Post activity ID                                      | `"7398351581915652096"`                 |
| `paginationToken` | string | No             | Token for next page                                   | `"token123"`                            |
| `page`            | number | No             | Page number (default: 1)                              | `1`                                     |
| `limit`           | number | No             | Items per page (default: 10)                          | `10`                                    |
| `sortOrder`       | enum   | No             | Sort order of comments                                | `"RECENT"` or `"RELEVANCE"`             |
| `numberReplies`   | number | No             | Number of replies to include per comment (default: 1) | `3`                                     |

\* **Exactly one** of these identifiers must be provided.

### Post Comment Replies

| Field    | Type   | Required | Description                   | Example                                                                          |
| -------- | ------ | -------- | ----------------------------- | -------------------------------------------------------------------------------- |
| `urn`    | string | **Yes**  | Comment URN                   | `"urn:li:fsd_comment:(7401616147365822465,urn:li:activity:7401608040224862208)"` |
| `cursor` | string | **Yes**  | Cursor from previous response | `"UFJFVklPVVNfMTc2NDg0NDEwNjk2MF9DTEVBTg=="`                                     |

### Post Reactions

| Field             | Type   | Required       | Description                  | Example                                 |
| ----------------- | ------ | -------------- | ---------------------------- | --------------------------------------- |
| `urn`             | string | One required\* | Post activity URN            | `"urn:li:activity:7398351581915652096"` |
| `id`              | string | One required\* | Post activity ID             | `"7398351581915652096"`                 |
| `reactionType`    | enum   | No             | Filter by reaction type      | `"LIKE"`                                |
| `paginationToken` | string | No             | Token for next page          | `"token123"`                            |
| `page`            | number | No             | Page number (default: 1)     | `1`                                     |
| `limit`           | number | No             | Items per page (default: 10) | `10`                                    |

\* **Exactly one** of these identifiers must be provided.

**Reaction Types**: `LIKE`, `CELEBRATE`, `SUPPORT`, `LOVE`, `INSIGHTFUL`, `FUNNY`

### Post Reposts

| Field             | Type   | Required | Description                  | Example                              |
| ----------------- | ------ | -------- | ---------------------------- | ------------------------------------ |
| `shareUrn`        | string | **Yes**  | Share URN from post          | `"urn:li:share:7400134916895592448"` |
| `paginationToken` | string | No       | Token for next page          | `"token123"`                         |
| `page`            | number | No       | Page number (default: 1)     | `1`                                  |
| `limit`           | number | No       | Items per page (default: 10) | `10`                                 |

---

## Response Schemas

### Post Detail (`IExtractedProfileActivityPost`)

See Profile Activity documentation for complete schema. Summary:

**Core Fields**:

```typescript
{
  id: string; // Post ID
  urn: string; // Post URN
  content: string; // Post text content
}
```

**Optional Fields**:

```typescript
{
  shareUrn?: string;       // URN for resharing
  author?: {               // Post author
    name: string;
    headline?: string;
    profilePicture?: Image[];
  };
  stats?: {                // Engagement metrics
    totalReactions: number;
    totalComments: number;
    totalShares: number | null;
    reactionTypes: Record<string, number>;
  };
  medias?: Image[];        // Attached images
  video?: VideoData;       // Video content
  poll?: PollData;         // Poll data
  job?: JobData;           // Job posting
  celebration?: CelebrationData;
  document?: DocumentData;
  serviceRequest?: ServiceRequestData;
  sharePost?: Post;        // Original post if this is a share
}
```

### Post Comment (`IExtractedCompanyPostComment`)

**Core Fields**:

```typescript
{
  urn: string;             // Comment URN
  createdAt: string;       // ISO 8601 timestamp
  isEdited: boolean;       // Edit status
  content: string;         // Comment text
  creator: {               // Comment author
    urn: string;
    name: string;
    avatar: Image[];
  };
  totalReplies: number;    // Reply count
  totalReactions: number;  // Reaction count
  reactionTypes: Record<string, number>; // Reaction breakdown
}
```

**Optional Fields**:

```typescript
{
  replies?: {              // Nested replies
    data: Comment[];
    pagination: {
      paginationToken: string | null;
      hasMore: boolean;
      currentPage: number;
      limit: number;
      paginationTokenExpiredAt: string | null;
    };
  };
}
```

### Post Reaction (`IExtractedPostReaction`)

**Core Fields**:

```typescript
{
  urn: string;             // Profile URN
  fullName: string;        // Reactor's name
  avatar: Image[];         // Profile picture
  reactionType: ReactionType; // Type of reaction
}
```

**Optional Fields**:

```typescript
{
  headline?: string;       // Reactor's headline/title
}
```

### Post Repost (`IExtractedRePost`)

**Core Fields**:

```typescript
{
  urn: string;             // Profile URN
  username: string;        // LinkedIn username
  fullName: string;        // Reposter's name
  avatar: Image[];         // Profile picture
  isQuotePost: boolean;    // Whether this is a quote post
}
```

**Optional Fields**:

```typescript
{
  quote?: string;          // Quote text (if isQuotePost is true)
}
```

---

## Field Descriptions

### Post Fields

- **slug**: Human-readable URL segment from LinkedIn post URLs
- **urn / id**: Use URN for API calls, ID is the numeric suffix
- **shareUrn**: Required for fetching reposts; different from post URN
- **content**: Main post text; may contain hashtags, mentions, links
- **sharePost**: Present when post is a reshare; contains original post data

### Comment Fields

- **urn**: Compound identifier including comment ID and post ID
- **isEdited**: True if edited after posting (shows "Edited" badge)
- **creator**: Can be a person or company (check URN prefix)
- **replies**: Only included when `numberReplies > 0` in query

### Reaction Fields

- **reactionType**: One of 6 LinkedIn reaction types
- **headline**: May be empty for privacy settings

### Repost Fields

- **isQuotePost**: True when user added commentary while resharing
- **quote**: Commentary added to reshare (only if `isQuotePost` is true)

---

## Enums & Constants

### Reaction Types

```typescript
enum LinkedinServiceReactionType {
  LIKE = 'LIKE',
  CELEBRATE = 'CELEBRATE',
  SUPPORT = 'SUPPORT',
  LOVE = 'LOVE',
  INSIGHTFUL = 'INSIGHTFUL',
  FUNNY = 'FUNNY',
}
```

### Sort Orders

```typescript
enum LinkedinServiceSortOrder {
  RELEVANCE = 'relevance',
  RECENT = 'recent',
}
```

---

## Example Responses

### Post Detail

```json
{
  "id": "7401683203205566464",
  "urn": "urn:li:activity:7401683203205566464",
  "content": "Asha and her team have done an incredible job turning GivingTuesday into a global phenomenon...",
  "shareUrn": "urn:li:share:7401683202635051008",
  "author": {
    "name": "Bill Gates",
    "headline": "Chair, Gates Foundation and Founder, Breakthrough Energy",
    "profilePicture": [...]
  },
  "stats": {
    "totalReactions": 569,
    "totalComments": 67,
    "totalShares": 25,
    "reactionTypes": {
      "LIKE": 488,
      "EMPATHY": 42,
      "PRAISE": 27,
      "APPRECIATION": 7,
      "INTEREST": 5
    }
  },
  "sharePost": {
    "id": "7401608040224862208",
    "urn": "urn:li:activity:7401608040224862208",
    "content": "Happy GivingTuesday! ...",
    "author": { ... },
    "stats": { ... },
    "medias": [...]
  }
}
```

### Post Comment with Replies

```json
{
  "urn": "urn:li:fsd_comment:(7398353433260359680,urn:li:activity:7398351581915652096)",
  "createdAt": "2025-11-23T13:35:13.250Z",
  "isEdited": true,
  "content": "This is super helpful for anyone getting into software engineering...",
  "creator": {
    "urn": "urn:li:member:568782032",
    "name": "Emmanuel Amadi",
    "avatar": [...]
  },
  "totalReplies": 1,
  "totalReactions": 2,
  "reactionTypes": {
    "APPRECIATION": 1,
    "LIKE": 1
  },
  "replies": {
    "data": [
      {
        "urn": "urn:li:fsd_comment:(7398353521231806464,urn:li:activity:7398351581915652096)",
        "createdAt": "2025-11-23T13:35:34.224Z",
        "isEdited": false,
        "content": "You're welcome.",
        "creator": { ... },
        "totalReplies": 0,
        "totalReactions": 1,
        "reactionTypes": { "LIKE": 1 }
      }
    ],
    "pagination": {
      "paginationToken": null,
      "hasMore": false,
      "currentPage": 1,
      "limit": 10,
      "paginationTokenExpiredAt": null
    }
  }
}
```

### Post Reaction

```json
{
  "urn": "urn:li:fsd_profile:ACoAACop7v4BmuZoJuHcUYmTPrrmEO6MuF4mpvY",
  "fullName": "Harshal Rathod",
  "avatar": [...],
  "reactionType": "LIKE",
  "headline": "React Developer | Front-End Developer | Tizen TV Application"
}
```

### Post Repost

```json
{
  "urn": "urn:li:fsd_profile:ACoAAFE95QsBmUMpnSmMjwUyJYJe6n1lYpLHDE0",
  "username": "phuonganh-recruiter",
  "fullName": "Phuong Anh",
  "isQuotePost": false,
  "avatar": [...]
}
```

---

## Best Practices

1. **Use appropriate identifier**:
   - `slug`: When parsing from LinkedIn URL
   - `id`: When you have the numeric ID
   - `urn`: When working with API responses

2. **Load comments progressively**:
   - Start with `numberReplies: 1` to get first reply
   - Fetch more replies separately using comment URN + cursor

3. **Filter reactions by type** - Useful for analytics (e.g., "most loved posts")

4. **Handle deleted posts** - API may return NOT_FOUND for removed content

5. **Quote posts vs reposts**:
   - `isQuotePost: true` means user added commentary
   - `isQuotePost: false` means simple repost
   - Use `quote` field to display added commentary

6. **Pagination cursors vs tokens**:
   - **Comments**: Use `paginationToken`
   - **Replies**: Use `cursor` (different format)
   - Don't confuse the two

7. **Reaction counts** - Sum `reactionTypes` values to verify `totalReactions`

8. **ShareUrn vs URN**:
   - `urn`: Activity identifier
   - `shareUrn`: Required for reposts endpoint
   - Both may be present in the same post

---

## Common Use Cases

### Get Post Details

```typescript
GET /api/post/detail?id=7398351581915652096
```

### Load Post Comments (Recent First)

```typescript
GET /api/post/comments?id=7398351581915652096&sortOrder=RECENT&numberReplies=3&limit=20
```

### Fetch Comment Replies

```typescript
GET /api/post/comments/replies?urn=urn:li:fsd_comment:(7401616147365822465,urn:li:activity:7401608040224862208)&cursor=UFJFVklPVVNfMTc2NDg0NDEwNjk2MF9DTEVBTg==
```

### Get All LIKE Reactions

```typescript
GET /api/post/reactions?id=7398351581915652096&reactionType=LIKE&limit=50
```

### Find Who Reposted

```typescript
GET /api/post/reposts?shareUrn=urn:li:share:7400134916895592448
```

### Extract Post ID from URL

```typescript
// From: https://www.linkedin.com/posts/username_slug-activity-7398351581915652096-abc
const postId = url.match(/activity-(\d+)/)[1]; // "7398351581915652096"
```
