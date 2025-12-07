# Group API Documentation

Access LinkedIn group information and group posts/discussions.

> ⚠️ **Note**: Group data availability depends on group privacy settings (public vs private), member status, and LinkedIn's API permissions.

---

## Query Parameters

### Group Info

| Field | Type   | Required       | Description | Example                    |
| ----- | ------ | -------------- | ----------- | -------------------------- |
| `urn` | string | One required\* | Group URN   | `"urn:li:fsd_group:66902"` |
| `id`  | string | One required\* | Group ID    | `"66902"`                  |

\* **Exactly one** of these identifiers must be provided.

### Group Posts

| Field             | Type   | Required       | Description                  | Example                      |
| ----------------- | ------ | -------------- | ---------------------------- | ---------------------------- |
| `id`              | string | One required\* | Group ID                     | `"2474261"`                  |
| `urn`             | string | One required\* | Group URN                    | `"urn:li:fsd_group:2474261"` |
| `paginationToken` | string | No             | Token for next page          | `"token123"`                 |
| `page`            | number | No             | Page number (default: 1)     | `1`                          |
| `limit`           | number | No             | Items per page (default: 10) | `10`                         |

\* **Exactly one** of these identifiers must be provided.

---

## Response Schemas

### Group Info (`IExtractedGroupInfo`)

**Core Fields**:

```typescript
{
  id: string;              // Group ID
  urn: string;             // Group URN
  rules: string;           // Group rules/guidelines
  createdAt: string;       // Group creation date (ISO 8601)
  logo: Image[];           // Group logo (multiple resolutions)
  name: string;            // Group name
  owners: GroupUser[];     // Group owners/administrators
  managers: GroupUser[];   // Group managers/moderators
  isPublic: boolean;       // Public vs private group
  description: string;     // Group description
  industry: string;        // Industry focus
  location: string;        // Geographic focus
  totalMembers: number;    // Member count
}
```

### Group User (`IExtractedGroupUser`)

**Core Fields**:

```typescript
{
  id: string;              // User ID
  urn: string;             // User URN
  username: string;        // LinkedIn username
  firstName: string;       // First name
  lastName: string;        // Last name
  avatar: Image[];         // Profile picture
  headline: string;        // User headline/title
}
```

### Group Posts (`IExtractedProfileActivityPost`)

Group posts use the same schema as profile activity posts. Core fields:

```typescript
{
  id: string;
  urn: string;
  content: string;
  shareUrn?: string;
  author?: {
    name: string;
    headline?: string;
    profilePicture?: Image[];
  };
  stats?: {
    totalReactions: number;
    totalComments: number;
    totalShares: number | null;
    reactionTypes: Record<string, number>;
  };
  medias?: Image[];
}
```

---

## Field Descriptions

### Group Info Fields

- **rules**: Group posting guidelines and community standards
- **isPublic**: `true` for open groups, `false` for member-only groups
- **owners**: Primary administrators with full control
- **managers**: Secondary moderators with limited admin permissions
- **industry**: Industry classification (e.g., "Technology", "Finance")
- **location**: Geographic region or "Global"
- **totalMembers**: Current member count

### Group User Fields

- **username**: Used to construct LinkedIn profile URL (`linkedin.com/in/{username}`)
- **headline**: Current job title or professional tagline
- **avatar**: Array of profile images at different resolutions

---

## Example Responses

### Group Info

```json
{
  "id": "66902",
  "urn": "urn:li:fsd_group:66902",
  "rules": "As Alumni of a vibrant, diverse, international community, your posts are welcome...",
  "createdAt": "2008-03-07T10:57:33.000Z",
  "logo": [
    {
      "height": 200,
      "width": 200,
      "url": "https://media.licdn.com/dms/image/.../group-logo_image-shrink_200x200/...",
      "expiredAt": "2025-12-13T08:00:00.000Z"
    }
  ],
  "name": "TASIS Alumni",
  "owners": [
    {
      "id": "ACoAAAAGrp8B6qxJMQZcQunvg8eFNuzi7iUTaFY",
      "urn": "urn:li:fsd_profile:ACoAAAAGrp8B6qxJMQZcQunvg8eFNuzi7iUTaFY",
      "username": "benjaminwilsonlinkedin",
      "firstName": "Ben",
      "lastName": "Wilson, SA",
      "avatar": [...],
      "headline": "Digital Transformation Leader | Data Governance"
    }
  ],
  "managers": [...],
  "isPublic": false,
  "description": "This group welcomes all worldwide graduates of TASIS schools...",
  "industry": "",
  "location": "Thorpe",
  "totalMembers": 1302
}
```

### Group Post

```json
{
  "id": "7402975672371138560",
  "urn": "urn:li:activity:7402975672371138560",
  "content": "Sustainable Trade Index 2025\nHinrich Foundation...",
  "shareUrn": "urn:li:groupPost:2474261-7402975671842521088",
  "author": {
    "name": "Fernando Antezana-Suarez",
    "headline": "INTERNATIONAL MULTILINGUAL DEVELOPMENT EXPERT...",
    "profilePicture": [...]
  },
  "stats": {
    "totalReactions": 5,
    "totalComments": 2,
    "totalShares": 0,
    "reactionTypes": {
      "LIKE": 5
    }
  }
}
```

---

## Best Practices

1. **Use ID when parsing URLs** - Extract from `linkedin.com/groups/{id}`

2. **Check `isPublic` before displaying** - Private group content may require authentication

3. **Display group rules prominently** - Help users understand posting guidelines

4. **Differentiate owners vs managers** - Different permission levels for moderation

5. **Handle empty managers/owners arrays** - Some groups may not have designated managers

6. **Group posts pagination** - Use `paginationToken` for efficient loading of discussions

7. **Respect member privacy** - Private groups may limit visible information

---

## Common Use Cases

### Get Group Details

```typescript
GET /api/group/info?id=66902
```

### Fetch Group Discussions

```typescript
GET /api/group/posts?urn=urn:li:fsd_group:2474261&limit=20
```

### Paginate Through Posts

```typescript
GET /api/group/posts?id=2474261&paginationToken=abc123&page=2
```
