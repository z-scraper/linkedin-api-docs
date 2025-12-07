# Company API Documentation

Access LinkedIn company profiles, posts, jobs, employees, and post comments.

> ⚠️ **Note**: Many fields are optional and depend on company privacy settings, data availability, and API permissions. Only fields listed as **Core** should be treated as always present.

---

## Query Parameters

### Company Profile

| Field       | Type   | Required       | Description               | Example                                         |
| ----------- | ------ | -------------- | ------------------------- | ----------------------------------------------- |
| `companyId` | string | One required\* | LinkedIn company ID       | `"1035"`                                        |
| `urn`       | string | One required\* | LinkedIn company URN      | `"urn:li:fsd_company:1035"`                     |
| `username`  | string | One required\* | Company LinkedIn username | `"microsoft"`                                   |
| `url`       | string | One required\* | Full LinkedIn company URL | `"https://www.linkedin.com/company/microsoft/"` |

\* **Exactly one** of these identifiers must be provided.

### Company Posts

| Field                              | Type   | Required | Description                       | Example      |
| ---------------------------------- | ------ | -------- | --------------------------------- | ------------ |
| `companyId / urn / username / url` | -      | **Yes**  | Company identifier (one required) | See above    |
| `filter`                           | enum   | No       | Filter posts by type              | `"ARTICLES"` |
| `paginationToken`                  | string | No       | Token for next page               | `"abc123"`   |
| `page`                             | number | No       | Page number (default: 1)          | `1`          |
| `limit`                            | number | No       | Items per page (default: 10)      | `10`         |

**Filter Types**: `IMAGES`, `DOCUMENTS`, `VIDEOS`, `ARTICLES`

### Company Post Comments

| Field             | Type   | Required | Description                  | Example                 |
| ----------------- | ------ | -------- | ---------------------------- | ----------------------- |
| `postId`          | string | **Yes**  | LinkedIn post ID             | `"7402164764480598016"` |
| `paginationToken` | string | No       | Token for next page          | `"token123"`            |
| `page`            | number | No       | Page number (default: 1)     | `1`                     |
| `limit`           | number | No       | Items per page (default: 10) | `10`                    |

### Company Jobs

| Field                              | Type   | Required | Description                       | Example                 |
| ---------------------------------- | ------ | -------- | --------------------------------- | ----------------------- |
| `companyId / urn / username / url` | -      | **Yes**  | Company identifier (one required) | -                       |
| `locationUrn`                      | string | No       | Filter by location URN            | `"urn:li:fsd_geo:1035"` |
| `paginationToken`                  | string | No       | Token for next page               | `"token123"`            |
| `page`                             | number | No       | Page number (default: 1)          | `1`                     |
| `limit`                            | number | No       | Items per page (default: 10)      | `10`                    |

### Company People

| Field                              | Type   | Required | Description                       | Example |
| ---------------------------------- | ------ | -------- | --------------------------------- | ------- |
| `companyId / urn / username / url` | -      | **Yes**  | Company identifier (one required) | -       |
| `page`                             | number | No       | Page number (default: 1)          | `1`     |
| `limit`                            | number | No       | Items per page (default: 10)      | `10`    |

---

## Response Schemas

### Company Profile (`IExtractedCompanyProfile`)

**Core Fields**:

```typescript
{
  id: string;                    // Company ID
  urn: string;                   // Company URN
  username: string;              // LinkedIn username
  name: string;                  // Company name
  tagline: string;               // Company tagline/headline
  description: string;           // Full company description
  websiteUrl: string;            // Company website
  industry: string;              // Industry classification
  companySize: string;           // Employee count range
  logo: Image[];                 // Company logo (multiple resolutions)
  coverImage: Image[];           // Cover/banner image
  followersCount: number;        // Total followers
  employeesOnLinkedIn: number;   // Employees with LinkedIn profiles
  createdAt: string;             // Company page creation date (ISO 8601)
  isPublic: boolean;             // Public company status
}
```

**Optional Fields**:

```typescript
{
  specialties?: string[];         // Company specialties/focus areas
  headquarters?: {                // HQ location
    country: string;
    area: string;
    city: string;
    postalCode: string;
    address: string;
  };
  locations?: LocationGroup[];    // All company locations
  affiliatedCompanies?: Array<{   // Parent/subsidiary companies
    name: string;
    logo: Image[];
    followersCount?: number;
    isYourCompany?: boolean;
  }>;
  fundingData?: {                 // Funding information
    lastFundingRound?: string;
    lastFundingAmount?: string;
    numFundingRounds?: number;
  };
  permissions?: CompanyPermissions; // User's admin permissions
  phone?: string;                  // Contact phone
  isVerified?: boolean;            // Verified organization
}
```

### Company Post (`IExtractedProfileActivityPost`)

See Profile Activity documentation for full post schema. Core fields:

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
  video?: VideoData;
  poll?: PollData;
  job?: JobData;
}
```

### Company Post Comment (`IExtractedCompanyPostComment`)

**Core Fields**:

```typescript
{
  urn: string;                  // Comment URN
  createdAt: string;            // ISO 8601 timestamp
  isEdited: boolean;            // Edit status
  content: string;              // Comment text
  creator: {                    // Comment author
    urn: string;
    name: string;
    avatar: Image[];
  };
  totalReplies: number;         // Reply count
  totalReactions: number;       // Reaction count
  reactionTypes: Record<string, number>; // Reaction breakdown
}
```

**Optional Fields**:

```typescript
{
  replies?: {                   // Nested replies (if numberReplies > 0)
    data: Comment[];
    pagination: PaginationInfo;
  };
}
```

### Company Job Card (`IExtractedCompanyJobCard`)

**Core Fields**:

```typescript
{
  urn: string; // Job URN
  id: string; // Job ID
  title: string; // Job title
  location: string; // Job location
  createdAt: string; // Posted date (ISO 8601)
}
```

### Company People (`IExtractedCompanyPeople`)

**Core Fields**:

```typescript
{
  id: string;          // Profile ID
  urn: string;         // Profile URN
  fullName: string;    // Employee name
  avatar: Image[];     // Profile picture
}
```

**Optional Fields**:

```typescript
{
  headline?: string;   // Job title/headline
  location?: string;   // Employee location
}
```

---

## Field Descriptions

### Company Profile Fields

- **tagline**: Short one-liner describing the company (appears below company name)
- **companySize**: Range like "10,001+ employees", "501-1,000 employees"
- **specialties**: Array of focus areas (e.g., ["Cloud Computing", "AI", "Enterprise Software"])
- **followersCount**: Total users following the company page
- **employeesOnLinkedIn**: Subset of employees with active LinkedIn profiles
- **affiliatedCompanies**: Parent company, subsidiaries, or related entities
- **locations**: All office locations grouped by region
- **permissions**: Only populated if authenticated user has admin access

### Post & Comment Fields

- **isEdited**: True if comment has been edited after initial posting
- **reactionTypes**: Object with reaction counts (e.g., `{ "LIKE": 45, "CELEBRATE": 12 }`)
- **shareUrn**: Present for shared/reposted content
- **stats.totalShares**: May be null if LinkedIn doesn't provide share count

---

## Enums & Constants

### Company Post Filter Types

```typescript
enum LinkedinServiceCompanyPostsFilterType {
  IMAGES = 'images',
  DOCUMENTS = 'documents',
  VIDEOS = 'videos',
  ARTICLES = 'articles',
}
```

---

## Example Responses

### Company Profile

```json
{
  "id": "1035",
  "urn": "urn:li:fsd_company:1035",
  "username": "microsoft",
  "name": "Microsoft",
  "tagline": "Every company is a software company",
  "description": "Microsoft's mission is to empower every person and organization...",
  "websiteUrl": "https://www.microsoft.com",
  "industry": "Software Development",
  "companySize": "10,001+ employees",
  "logo": [
    {
      "height": 200,
      "width": 200,
      "url": "https://media.licdn.com/dms/image/.../company-logo_200_200/...",
      "expiredAt": "2025-12-25T00:00:00.000Z"
    }
  ],
  "coverImage": [...],
  "followersCount": 27087322,
  "employeesOnLinkedIn": 234567,
  "createdAt": "2008-01-15T00:00:00.000Z",
  "isPublic": true,
  "specialties": ["Cloud Computing", "Artificial Intelligence", "Gaming"],
  "headquarters": {
    "country": "United States",
    "area": "Washington",
    "city": "Redmond",
    "postalCode": "98052",
    "address": "One Microsoft Way"
  }
}
```

### Company Post Comment

```json
{
  "urn": "urn:li:fsd_comment:(7402227585520431104,urn:li:activity:7402164764480598016)",
  "createdAt": "2025-12-04T06:09:43.127Z",
  "isEdited": true,
  "content": "Couldn't agree more! Real leadership has nothing to do with titles.",
  "creator": {
    "urn": "urn:li:company:4815482",
    "name": "Thrymr Software",
    "avatar": [...]
  },
  "totalReplies": 0,
  "totalReactions": 15,
  "reactionTypes": {
    "LIKE": 12,
    "APPRECIATION": 3
  }
}
```

---

## Best Practices

1. **Use the identifier most convenient for your use case**:
   - `companyId`: When you have the numeric ID
   - `username`: Most human-readable (e.g., from URL slug)
   - `urn`: When working with LinkedIn API responses
   - `url`: When parsing full LinkedIn URLs

2. **Handle pagination tokens**:
   - Store `paginationToken` from response
   - Pass it to next request to continue pagination
   - Token may be null when no more pages exist

3. **Company posts are same schema as profile posts** - Reuse post processing logic

4. **Location URN for job filtering** - Get from search metadata API (`/api/search/metadata/location`)

5. **Optional fields vary widely**:
   - Startups may not have `headquarters` or `fundingData`
   - Non-admin users won't see `permissions`
   - Some companies hide employee counts

6. **Image URLs have expiration** - Check `expiredAt` field and refresh if needed

---

## Common Use Cases

### Get Company Overview

```typescript
GET /api/company/profile?username=microsoft
```

### Fetch Company Articles Only

```typescript
GET /api/company/posts?companyId=1035&filter=ARTICLES&limit=20
```

### Load Post Comments

```typescript
GET /api/company/post-comments?postId=7402164764480598016&limit=50
```

### Find Jobs at Specific Location

```typescript
GET /api/company/jobs?username=microsoft&locationUrn=urn:li:fsd_geo:103644278
```

### List Company Employees

```typescript
GET /api/company/people?url=https://www.linkedin.com/company/microsoft/&page=1
```
