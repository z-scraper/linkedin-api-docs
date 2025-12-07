# Profile Recommendations API Documentation

Access recommendations (endorsements) given to and received by a LinkedIn user.

> ⚠️ **Note**: Recommendations are public endorsements written by connections. Availability depends on user privacy settings and whether they've requested/given recommendations.

---

## Query Parameters

### Profile Recommendations

| Field             | Type   | Required       | Description                  | Example                                                        |
| ----------------- | ------ | -------------- | ---------------------------- | -------------------------------------------------------------- |
| `username`        | string | One required\* | LinkedIn username            | `"williamhgates"`                                              |
| `url`             | string | One required\* | Full LinkedIn profile URL    | `"https://www.linkedin.com/in/williamhgates/"`                 |
| `urn`             | string | One required\* | Profile URN                  | `"urn:li:fsd_profile:ACoAAA8BYqEBCGLg_vT_ca6mMEqkpp9nVffJ3hc"` |
| `page`            | number | No             | Page number (default: 1)     | `1`                                                            |
| `limit`           | number | No             | Items per page (default: 10) | `10`                                                           |
| `paginationToken` | string | No             | Token for next page          | `"token123"`                                                   |

\* **Exactly one** of these identifiers must be provided.

---

## Response Schema

### Recommendation (`IExtractedProfileRecommendation`)

**Core Fields**:

```typescript
{
  direction: 'RECEIVED' | 'GIVEN'; // Recommendation direction
  actor: Actor; // Person who wrote/received recommendation
  relation: string; // Professional relationship
  createdAt: string; // ISO 8601 timestamp
  content: string; // Recommendation text
}
```

---

## Detailed Field Schemas

### Actor (`ILinkedinProfileRecommendationsActor`)

**Core Fields**:

```typescript
{
  fullName: string; // Actor's full name
}
```

**Optional Fields**:

```typescript
{
  urn?: string; // Actor's profile URN
  headline?: string; // Actor's professional headline
  image?: Image[]; // Actor's profile picture (multiple resolutions)
}
```

---

## Field Descriptions

### Direction

- **RECEIVED**: Recommendations the profile owner has received from others
- **GIVEN**: Recommendations the profile owner has written for others
- Most API calls return RECEIVED recommendations (what others say about the user)

### Actor

- **For RECEIVED**: The person who wrote the recommendation
- **For GIVEN**: The person who received the recommendation
- Actor data includes their current profile info (name, headline, picture)

### Relation

Common relationship types:

- "{Actor} worked with {User} on the same team"
- "{Actor} worked with {User} but at different companies"
- "{Actor} managed {User} directly"
- "{User} managed {Actor} directly"
- "{Actor} was senior to {User} but didn't manage directly"
- "{Actor} reported to {User} but in a different group"
- "{Actor} was {User}'s client"
- "{Actor} worked with {User} but they were at different companies"
- "{Actor} was a client of {User}'s"
- "{Actor} studied with {User}"

### Content

- Full recommendation text (typically 100-500 characters)
- May include rich text formatting (line breaks, emphasis)
- No character limit enforced by LinkedIn
- Often includes specific projects, skills, or achievements

### Created At

- ISO 8601 timestamp of when recommendation was written
- Format: `YYYY-MM-DDTHH:mm:ss.sssZ`
- Recommendations can be very old (years) or recent

---

## Example Responses

### Received Recommendation

```json
{
  "direction": "RECEIVED",
  "actor": {
    "urn": "urn:li:fsd_profile:ACoAAAHT5BgB_1234567890",
    "fullName": "Jane Smith",
    "headline": "Engineering Manager at Microsoft",
    "image": [
      {
        "height": 100,
        "width": 100,
        "url": "https://media.licdn.com/dms/image/...",
        "expiredAt": "2025-12-25T00:00:00.000Z"
      },
      {
        "height": 200,
        "width": 200,
        "url": "https://media.licdn.com/dms/image/...",
        "expiredAt": "2025-12-25T00:00:00.000Z"
      }
    ]
  },
  "relation": "Jane managed John directly",
  "createdAt": "2023-05-15T14:30:00.000Z",
  "content": "John is an exceptional software engineer with deep expertise in distributed systems. During our time working together on the Azure team, he consistently delivered high-quality code and mentored junior developers. His ability to solve complex technical challenges and communicate effectively made him an invaluable team member. I highly recommend John for any senior engineering role."
}
```

### Given Recommendation

```json
{
  "direction": "GIVEN",
  "actor": {
    "urn": "urn:li:fsd_profile:ACoAAABC123D_9876543210",
    "fullName": "Mike Johnson",
    "headline": "Product Designer at Google",
    "image": [...]
  },
  "relation": "John worked with Mike on the same team",
  "createdAt": "2024-11-20T10:15:00.000Z",
  "content": "Mike is a talented designer with a keen eye for user experience. His designs for our mobile app were both beautiful and functional. He's a great collaborator and always open to feedback."
}
```

---

## Best Practices

1. **Separate received vs given**:

   ```typescript
   const received = recommendations.filter((r) => r.direction === 'RECEIVED');
   const given = recommendations.filter((r) => r.direction === 'GIVEN');
   ```

2. **Display recommendations chronologically** (newest first):

   ```typescript
   const sorted = recommendations.sort(
     (a, b) => new Date(b.createdAt).getTime() - new Date(a.createdAt).getTime()
   );
   ```

3. **Format timestamps** for readability:

   ```typescript
   function formatDate(isoString: string): string {
     const date = new Date(isoString);
     return date.toLocaleDateString('en-US', {
       year: 'numeric',
       month: 'long',
     });
   }
   ```

4. **Parse relationship text** to extract roles:

   ```typescript
   function parseRelationship(relation: string): { type: string; detail: string } {
     if (relation.includes('managed')) {
       return { type: 'Manager', detail: relation };
     }
     if (relation.includes('worked with')) {
       return { type: 'Colleague', detail: relation };
     }
     if (relation.includes('client')) {
       return { type: 'Client', detail: relation };
     }
     return { type: 'Connection', detail: relation };
   }
   ```

5. **Truncate long recommendations** for list views:

   ```typescript
   function truncate(text: string, maxLength: number = 200): string {
     if (text.length <= maxLength) return text;
     return text.slice(0, maxLength) + '...';
   }
   ```

6. **Handle missing actor data gracefully**:

   ```typescript
   const actorName = rec.actor.fullName || 'LinkedIn Member';
   const actorHeadline = rec.actor.headline || 'Professional';
   ```

7. **Group by relationship type** for insights:

   ```typescript
   const byType = recommendations.reduce(
     (acc, rec) => {
       const type = parseRelationship(rec.relation).type;
       acc[type] = (acc[type] || 0) + 1;
       return acc;
     },
     {} as Record<string, number>
   );
   ```

---

## Common Use Cases

### Get All Recommendations Received

```typescript
GET /api/profile/recommendations?username=williamhgates&limit=50
```

### Filter by Direction

```typescript
const receivedRecs = response.filter((r) => r.direction === 'RECEIVED');
```

### Display Recent Recommendations

```typescript
const recent = recommendations
  .filter((r) => new Date(r.createdAt) > new Date('2024-01-01'))
  .slice(0, 5);
```

### Count Recommendations by Type

```typescript
const managerRecs = recommendations.filter((r) =>
  r.relation.toLowerCase().includes('managed')
).length;
```

### Extract Key Skills from Content

```typescript
function extractSkills(recommendations: Recommendation[]): string[] {
  const skillKeywords = [
    'leadership',
    'engineering',
    'management',
    'design',
    'communication',
    'technical',
  ];
  const found = new Set<string>();
  recommendations.forEach((rec) => {
    skillKeywords.forEach((skill) => {
      if (rec.content.toLowerCase().includes(skill)) {
        found.add(skill);
      }
    });
  });
  return Array.from(found);
}
```

### Build Social Proof Section

```typescript
const socialProof = {
  totalRecommendations: received.length,
  managerRecommendations: received.filter((r) => r.relation.includes('managed')).length,
  recentRecommendations: received.filter(
    (r) => new Date(r.createdAt) > new Date(Date.now() - 365 * 24 * 60 * 60 * 1000)
  ).length,
};
```

### Find Recommendations from Specific Company

```typescript
const microsoftRecs = recommendations.filter((r) =>
  r.actor.headline?.toLowerCase().includes('microsoft')
);
```

---

## Notes

- **Privacy**: Recommendations are public; most users have at least a few
- **Quality over quantity**: Most professionals have 5-20 recommendations
- **Direction filter**: Currently returns both RECEIVED and GIVEN; filter client-side if needed
- **Performance**: Recommendation endpoint is fast; safe to call frequently
- **Updates**: Recommendations rarely change once written; cache for 7-30 days
- **Mutual recommendations**: People often recommend each other; check for bidirectional pairs
- **Image expiration**: Actor profile pictures expire; refresh before displaying

---

## API Response Structure

Recommendations are returned as an array:

```json
[
  {
    "direction": "RECEIVED",
    "actor": {...},
    "relation": "...",
    "createdAt": "...",
    "content": "..."
  },
  {
    "direction": "GIVEN",
    "actor": {...},
    "relation": "...",
    "createdAt": "...",
    "content": "..."
  }
]
```

Use pagination (`page`, `limit`, `paginationToken`) for profiles with many recommendations (rare).
