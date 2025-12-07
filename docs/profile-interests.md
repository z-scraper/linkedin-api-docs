# Profile Interests API Documentation

Access a user's LinkedIn interests including companies, schools, groups, and newsletters they follow.

> ⚠️ **Note**: Interests data availability depends on user privacy settings. Users can control who sees their interests, so this data may be limited or unavailable for many profiles.

---

## Query Parameters

### Profile Interests

| Field             | Type   | Required       | Description                  | Example                                                        |
| ----------------- | ------ | -------------- | ---------------------------- | -------------------------------------------------------------- |
| `username`        | string | One required\* | LinkedIn username            | `"markrussinovich"`                                            |
| `url`             | string | One required\* | Full LinkedIn profile URL    | `"https://www.linkedin.com/in/markrussinovich/"`               |
| `urn`             | string | One required\* | Profile URN                  | `"urn:li:fsd_profile:ACoAAA8BYqEBCGLg_vT_ca6mMEqkpp9nVffJ3hc"` |
| `page`            | number | No             | Page number (default: 1)     | `1`                                                            |
| `limit`           | number | No             | Items per page (default: 10) | `10`                                                           |
| `paginationToken` | string | No             | Token for next page          | `"token123"`                                                   |

\* **Exactly one** of these identifiers must be provided.

---

## Response Schema

### Profile Interests Response

```typescript
{
  companies?: CompanyOrSchool[];
  schools?: CompanyOrSchool[];
  groups?: Group[];
  newsletters?: Newsletter[];
}
```

All sections are optional and may be empty arrays if user hasn't followed anything or has privacy restrictions.

---

## Detailed Field Schemas

### Company or School (`IExtractedProfileInterestCompanyOrSchool`)

**Core Fields**:

```typescript
{
  name: string; // Company or school name
}
```

**Optional Fields**:

```typescript
{
  urn?: string; // Entity URN
  logo?: Image[]; // Logo images (multiple resolutions)
  followersCount?: number; // Total follower count
  url?: string; // LinkedIn page URL
}
```

---

### Group (`IExtractedProfileInterestGroup`)

**Core Fields**:

```typescript
{
  name: string; // Group name
}
```

**Optional Fields**:

```typescript
{
  urn?: string; // Group URN
  logo?: Image[]; // Group logo (multiple resolutions)
  membersCount?: number; // Total member count
  url?: string; // Group URL
}
```

---

### Newsletter (`IExtractedProfileInterestNewsletter`)

**Core Fields**:

```typescript
{
  title: string; // Newsletter title
}
```

**Optional Fields**:

```typescript
{
  description?: string; // Newsletter description
  frequency?: string; // Publishing frequency
  coverImage?: Image[]; // Newsletter cover image
  url?: string; // Newsletter URL
  publisherName?: string; // Creator/publisher name
  publisherImage?: Image[]; // Publisher profile picture
  publisherUrn?: string; // Publisher URN
}
```

---

## Field Descriptions

### Company/School Interests

- **name**: Organization name as displayed on LinkedIn
- **urn**: Unique identifier for the organization (format: `urn:li:fsd_company:{id}` or `urn:li:fsd_school:{id}`)
- **followersCount**: May be approximate for large organizations (e.g., "1M+" displayed as `1000000`)
- **url**: Direct link to organization's LinkedIn page

### Group Interests

- **name**: Group name
- **membersCount**: Total number of group members
- **url**: Direct link to group page (format: `https://www.linkedin.com/groups/{id}`)

### Newsletter Interests

- **title**: Newsletter name
- **frequency**: Common values: "weekly", "biweekly", "monthly", "daily"
- **publisherName**: Individual or company that publishes the newsletter
- **coverImage**: Newsletter's featured image (multiple resolutions)

### Image URLs

- All images include multiple resolutions (24x24, 48x48, 72x72, 92x92, 200x200, 400x400)
- Each image has an `expiredAt` timestamp (typically 30-90 days)
- Re-fetch data before expiration to get fresh URLs

---

## Example Responses

### Companies Followed

```json
{
  "companies": [
    {
      "name": "Microsoft",
      "urn": "urn:li:fsd_company:1035",
      "followersCount": 24567890,
      "url": "https://www.linkedin.com/company/microsoft/",
      "logo": [
        {
          "height": 200,
          "width": 200,
          "url": "https://media.licdn.com/dms/image/...",
          "expiredAt": "2025-12-25T00:00:00.000Z"
        }
      ]
    }
  ]
}
```

### Schools Followed

```json
{
  "schools": [
    {
      "name": "Stanford University",
      "urn": "urn:li:fsd_company:2624",
      "followersCount": 3456789,
      "url": "https://www.linkedin.com/school/stanford-university/",
      "logo": [...]
    }
  ]
}
```

### Groups Joined

```json
{
  "groups": [
    {
      "name": "Sysinternals",
      "urn": "urn:li:fsd_group:15539016",
      "membersCount": 3252,
      "url": "https://www.linkedin.com/groups/15539016",
      "logo": [
        {
          "height": 24,
          "width": 24,
          "url": "https://media.licdn.com/dms/image/...",
          "expiredAt": "2025-12-13T06:00:00.000Z"
        },
        {
          "height": 200,
          "width": 200,
          "url": "https://media.licdn.com/dms/image/...",
          "expiredAt": "2025-12-13T06:00:00.000Z"
        }
      ]
    }
  ]
}
```

### Newsletters Subscribed

```json
{
  "newsletters": [
    {
      "title": "Emanuel's Daily News",
      "description": "The latest Economic, Stock Equity, Crypto, NFT and Web3.",
      "frequency": "biweekly",
      "coverImage": [
        {
          "height": 300,
          "width": 268,
          "url": "https://media.licdn.com/dms/image/...",
          "expiredAt": "2025-12-25T00:00:00.000Z"
        }
      ],
      "publisherName": "Emanuel Guzman",
      "publisherUrn": "urn:li:fsd_profile:ACoAABD7utsBqf3IE2qY37aKHPVF-WklS-4aCA8",
      "publisherImage": [...],
      "url": "https://www.linkedin.com/newsletters/..."
    }
  ]
}
```

---

## Best Practices

1. **Handle empty arrays** - Most profiles have limited interests data:

   ```typescript
   const companies = data.companies || [];
   const groups = data.groups || [];
   ```

2. **Pagination for popular profiles**:

   ```typescript
   // Influencers may follow hundreds of entities
   GET /api/profile/interests?username=user&limit=50&page=2
   ```

3. **Display follower/member counts with formatting**:

   ```typescript
   function formatCount(count?: number): string {
     if (!count) return '0';
     if (count >= 1000000) return `${(count / 1000000).toFixed(1)}M+`;
     if (count >= 1000) return `${(count / 1000).toFixed(1)}K+`;
     return count.toString();
   }
   ```

4. **Newsletter frequency display**:

   ```typescript
   const frequencyLabels = {
     daily: 'Daily',
     weekly: 'Weekly',
     biweekly: 'Every 2 weeks',
     monthly: 'Monthly',
   };
   ```

5. **Use URNs for API operations** - Store URNs to fetch detailed info about followed entities

6. **Check for expired images** before rendering

7. **Privacy fallback** - If all arrays are empty, user likely has strict privacy settings

---

## Common Use Cases

### Get All Interests

```typescript
GET /api/profile/interests?username=markrussinovich&limit=50
```

### Find Shared Interests

```typescript
// Compare two profiles' companies
const user1Companies = new Set(profile1.companies.map((c) => c.urn));
const sharedCompanies = profile2.companies.filter((c) => user1Companies.has(c.urn));
```

### Discover Groups by Topic

```typescript
const techGroups = interests.groups.filter((g) =>
  ['tech', 'software', 'engineering'].some((keyword) => g.name.toLowerCase().includes(keyword))
);
```

### Find Newsletter Creators

```typescript
const creatorUrns = interests.newsletters.map((n) => n.publisherUrn).filter(Boolean);
// Use URNs to fetch publisher profiles
```

### Build Interest Graph

```typescript
const interestMap = {
  companies: interests.companies?.map((c) => ({
    type: 'company',
    name: c.name,
    followers: c.followersCount,
  })),
  groups: interests.groups?.map((g) => ({
    type: 'group',
    name: g.name,
    members: g.membersCount,
  })),
};
```

### Filter by Follower Count

```typescript
const popularCompanies = interests.companies.filter((c) => (c.followersCount || 0) > 100000);
```

---

## Notes

- **Privacy**: Many users hide their interests; expect empty responses
- **Performance**: Interests endpoint is relatively fast; safe to call frequently
- **Pagination**: Most profiles follow <100 entities; pagination rarely needed
- **Updates**: Interests change as users follow/unfollow; consider caching for 24-48 hours
- **Newsletter data**: Newsletters are a newer LinkedIn feature; older profiles may not follow any
