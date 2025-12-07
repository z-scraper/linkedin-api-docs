# Search API Documentation

Search across LinkedIn for people, companies, jobs, posts, products, services, courses, schools, groups, and events.

> ⚠️ **Note**: Search results depend on LinkedIn's search algorithm, user privacy settings, and data availability. Results are paginated and may vary based on search parameters.

---

## Search Endpoints Overview

| Endpoint            | Description                  | Primary Use Case                   |
| ------------------- | ---------------------------- | ---------------------------------- |
| `/search/people`    | Search for LinkedIn profiles | Find professionals, recruiters     |
| `/search/companies` | Search for companies         | Company research, lead generation  |
| `/search/jobs`      | Search for job postings      | Job discovery, market analysis     |
| `/search/posts`     | Search for LinkedIn posts    | Content discovery, trend analysis  |
| `/search/products`  | Search for products          | Product research, competitor intel |
| `/search/services`  | Search for service providers | Find freelancers, consultants      |
| `/search/courses`   | Search for LinkedIn Learning | Skill development, training        |
| `/search/schools`   | Search for educational inst. | Alumni networks, recruiting        |
| `/search/groups`    | Search for LinkedIn groups   | Community discovery                |
| `/search/events`    | Search for LinkedIn events   | Networking, event discovery        |

---

## Common Query Parameters

All search endpoints share these base parameters:

| Field             | Type   | Required | Description                  | Example      |
| ----------------- | ------ | -------- | ---------------------------- | ------------ |
| `keywords`        | string | **Yes**  | Search query                 | `"engineer"` |
| `page`            | number | No       | Page number (default: 1)     | `1`          |
| `limit`           | number | No       | Items per page (default: 10) | `10`         |
| `paginationToken` | string | No       | Token for next page          | `"token123"` |

---

## 1. People Search

### Query Parameters

| Field               | Type     | Required | Description                                     | Example               |
| ------------------- | -------- | -------- | ----------------------------------------------- | --------------------- |
| `keywords`          | string   | **Yes**  | Search query                                    | `"software engineer"` |
| `location`          | string[] | No       | Location IDs (from `/search/metadata/location`) | `["91000013"]`        |
| `firstName`         | string   | No       | First name filter                               | `"John"`              |
| `lastName`          | string   | No       | Last name filter                                | `"Smith"`             |
| `title`             | string   | No       | Job title filter                                | `"CEO"`               |
| `company`           | string   | No       | Company ID (from `/search/company`)             | `"1035"`              |
| `school`            | string   | No       | School ID (from `/search/school`)               | `"101409"`            |
| `currentCompanies`  | string[] | No       | Current company IDs                             | `["1035"]`            |
| `industries`        | string[] | No       | Industry IDs (from `/search/metadata/industry`) | `["96", "14"]`        |
| `schoolFilters`     | string[] | No       | School IDs filter                               | `["101409"]`          |
| `passCompanies`     | string[] | No       | Past company IDs                                | `["1035"]`            |
| `services`          | string[] | No       | Service category IDs                            | `["826", "71"]`       |
| `languages`         | enum[]   | No       | Profile languages                               | `["ENGLISH"]`         |
| `isOpenToVolunteer` | boolean  | No       | Filter by volunteer availability                | `true`                |
| `page`              | number   | No       | Page number (default: 1)                        | `1`                   |
| `limit`             | number   | No       | Items per page (default: 10)                    | `10`                  |
| `paginationToken`   | string   | No       | Token for next page                             | `"token123"`          |

### Response Schema

```typescript
{
  urn: string; // Profile URN
  fullName: string; // Full name
  avatar: Image[]; // Profile pictures
  headline?: string; // Professional headline
  location?: string; // Location
}
```

### Example

```typescript
GET /api/search/people?keywords=software%20engineer&location[]=91000013&currentCompanies[]=1035&limit=20
```

---

## 2. Company Search

### Query Parameters

| Field             | Type     | Required | Description                                     | Example         |
| ----------------- | -------- | -------- | ----------------------------------------------- | --------------- |
| `keywords`        | string   | **Yes**  | Search query                                    | `"microsoft"`   |
| `location`        | string[] | No       | Location IDs (from `/search/metadata/location`) | `["91000013"]`  |
| `industries`      | string[] | No       | Industry IDs (from `/search/metadata/industry`) | `["96", "14"]`  |
| `companySizes`    | enum[]   | No       | Company size filters                            | `["SIZE_1_10"]` |
| `page`            | number   | No       | Page number (default: 1)                        | `1`             |
| `limit`           | number   | No       | Items per page (default: 10)                    | `10`            |
| `paginationToken` | string   | No       | Token for next page                             | `"token123"`    |

**Company Size Enums**:

- `SIZE_1_10`: 1-10 employees
- `SIZE_11_50`: 11-50 employees
- `SIZE_51_200`: 51-200 employees
- `SIZE_201_500`: 201-500 employees
- `SIZE_501_1000`: 501-1,000 employees
- `SIZE_1001_5000`: 1,001-5,000 employees
- `SIZE_5001_10000`: 5,001-10,000 employees
- `SIZE_10001_PLUS`: 10,001+ employees

### Response Schema

```typescript
{
  id: string; // Company ID
  urn: string; // Company URN
  name: string; // Company name
  logo: Image[]; // Company logos
  headline?: string; // Company tagline
  followersCount?: number; // Follower count
}
```

---

## 3. Job Search

### Query Parameters

| Field              | Type     | Required | Description                                       | Example                          |
| ------------------ | -------- | -------- | ------------------------------------------------- | -------------------------------- |
| `keywords`         | string   | **Yes**  | Search query                                      | `"software engineer"`            |
| `sortBy`           | enum     | No       | Sort order                                        | `"RECENT"`                       |
| `datePosted`       | enum     | No       | Date posted filter                                | `"PAST_24_HOURS"`                |
| `experienceLevels` | enum[]   | No       | Experience level filters                          | `["ENTRY_LEVEL"]`                |
| `companies`        | string[] | No       | Company IDs (from `/search/company`)              | `["1035"]`                       |
| `jobTypes`         | enum[]   | No       | Job type filters                                  | `["FULL_TIME"]`                  |
| `remoteStatus`     | enum[]   | No       | Remote work filters                               | `["REMOTE"]`                     |
| `isEasyApply`      | boolean  | No       | Easy Apply jobs only                              | `true`                           |
| `isVerified`       | boolean  | No       | Verified jobs only                                | `true`                           |
| `locations`        | string[] | No       | Location IDs (from `/search/metadata/location`)   | `["91000013"]`                   |
| `industries`       | string[] | No       | Industry IDs (from `/search/metadata/industry`)   | `["96", "14"]`                   |
| `jobFunctions`     | string[] | No       | Job function IDs (from `/search/metadata/job-fn`) | `["826"]`                        |
| `titles`           | enum[]   | No       | Job title filters                                 | `["SENIOR_SOFTWARE_ENGINEER"]`   |
| `benefits`         | enum[]   | No       | Benefit filters                                   | `["MEDICAL_INSURANCE"]`          |
| `commitments`      | enum[]   | No       | Company commitment filters                        | `["CAREER_GROWTH_AND_LEARNING"]` |
| `page`             | number   | No       | Page number (default: 1)                          | `1`                              |
| `limit`            | number   | No       | Items per page (default: 10)                      | `10`                             |
| `paginationToken`  | string   | No       | Token for next page                               | `"token123"`                     |

**Sort By**: `RECENT`, `RELEVANT`

**Date Posted**: `PAST_24_HOURS`, `PAST_WEEK`, `PAST_MONTH`, `ANY_TIME`

**Experience Levels**: `INTERNSHIP`, `ENTRY_LEVEL`, `ASSOCIATE`, `MID_SENIOR`, `DIRECTOR`, `EXECUTIVE`

**Job Types**: `FULL_TIME`, `PART_TIME`, `CONTRACT`, `TEMPORARY`, `VOLUNTEER`, `INTERNSHIP`, `OTHER`

**Remote Status**: `REMOTE`, `ON_SITE`, `HYBRID`

### Response Schema

```typescript
{
  id: string; // Job ID
  urn: string; // Job URN
  title: string; // Job title
  companyName: string; // Company name
  companyLogo: Image[]; // Company logo
  location?: string; // Job location
  createdAt?: string; // Posted date (ISO 8601)
}
```

---

## 4. Posts Search

### Query Parameters

| Field              | Type     | Required | Description                                 | Example               |
| ------------------ | -------- | -------- | ------------------------------------------- | --------------------- |
| `keywords`         | string   | **Yes**  | Search query                                | `"AI trends"`         |
| `sortBy`           | enum     | No       | Sort order                                  | `"LATEST"`            |
| `datePosted`       | enum     | No       | Date posted filter                          | `"PASS_24_HOURS"`     |
| `postType`         | enum     | No       | Post type filter                            | `"IMAGES"`            |
| `authorIndustries` | string[] | No       | Author industry IDs                         | `["96", "14"]`        |
| `authorKeywords`   | string   | No       | Author title/company keywords               | `"Software Engineer"` |
| `authorCompanies`  | string[] | No       | Author company IDs (from `/search/company`) | `["1035"]`            |
| `page`             | number   | No       | Page number (default: 1)                    | `1`                   |
| `limit`            | number   | No       | Items per page (default: 10)                | `10`                  |
| `paginationToken`  | string   | No       | Token for next page                         | `"token123"`          |

**Sort By**: `LATEST`, `RELEVANCE`, `TOP`

**Date Posted**: `PASS_24_HOURS`, `PASS_WEEK`, `PASS_MONTH`, `ANY_TIME`

**Post Types**: `IMAGES`, `DOCUMENTS`, `VIDEOS`, `ARTICLES`, `JOBS`, `POLLS`

### Response Schema

Same as Profile Activity Post schema (see `profile-activity.md`)

---

## 5. Product Search

### Query Parameters

| Field               | Type     | Required | Description                                            | Example      |
| ------------------- | -------- | -------- | ------------------------------------------------------ | ------------ |
| `keywords`          | string   | **Yes**  | Search query                                           | `"CRM"`      |
| `productCategories` | string[] | No       | Product category IDs (from `/search/metadata/product`) | `["826"]`    |
| `productCompanies`  | string[] | No       | Company IDs (from `/search/company`)                   | `["1035"]`   |
| `page`              | number   | No       | Page number (default: 1)                               | `1`          |
| `limit`             | number   | No       | Items per page (default: 10)                           | `10`         |
| `paginationToken`   | string   | No       | Token for next page                                    | `"token123"` |

### Response Schema

```typescript
{
  id: string; // Product ID
  urn: string; // Product URN
  title: string; // Product name
  logo: Image[]; // Product logo
  headline?: string; // Product tagline
  description?: string; // Product description
  location?: string; // Product location
}
```

---

## 6. Service Search

### Query Parameters

| Field               | Type     | Required | Description                                            | Example           |
| ------------------- | -------- | -------- | ------------------------------------------------------ | ----------------- |
| `keywords`          | string   | **Yes**  | Search query                                           | `"web developer"` |
| `location`          | string[] | No       | Location IDs (from `/search/metadata/location`)        | `["91000013"]`    |
| `serviceCategories` | string[] | No       | Service category IDs (from `/search/metadata/service`) | `["826", "71"]`   |
| `languages`         | enum[]   | No       | Service provider languages                             | `["ENGLISH"]`     |
| `page`              | number   | No       | Page number (default: 1)                               | `1`               |
| `limit`             | number   | No       | Items per page (default: 10)                           | `10`              |
| `paginationToken`   | string   | No       | Token for next page                                    | `"token123"`      |

### Response Schema

```typescript
{
  id: string; // Service provider ID
  urn: string; // Service provider URN
  title: string; // Service title
  services: string[]; // List of services offered
  fullName: string; // Provider name
  avatar: Image[]; // Provider avatar
  location?: string; // Provider location
  headline?: string; // Provider headline
}
```

---

## 7. Course Search

### Query Parameters

| Field             | Type    | Required | Description                  | Example             |
| ----------------- | ------- | -------- | ---------------------------- | ------------------- |
| `keywords`        | string  | **Yes**  | Search query                 | `"python"`          |
| `level`           | enum[]  | No       | Course level filters         | `["BEGINNER"]`      |
| `timeToComplete`  | enum[]  | No       | Duration filters             | `["UNDER_10_MINS"]` |
| `software`        | enum[]  | No       | Software filters             | `["MAC_OS"]`        |
| `subjectTopic`    | enum[]  | No       | Subject topic filters        | `["BUSINESS"]`      |
| `isPMI`           | boolean | No       | PMI certified courses only   | `true`              |
| `page`            | number  | No       | Page number (default: 1)     | `1`                 |
| `limit`           | number  | No       | Items per page (default: 10) | `10`                |
| `paginationToken` | string  | No       | Token for next page          | `"token123"`        |

**Course Levels**: `BEGINNER`, `INTERMEDIATE`, `ADVANCED`, `ALL_LEVELS`

**Time to Complete**: `UNDER_10_MINS`, `10_30_MINS`, `30_60_MINS`, `1_3_HOURS`, `3_6_HOURS`, `6_12_HOURS`, `12_24_HOURS`, `OVER_24_HOURS`

**Subject Topics**: `BUSINESS`, `CREATIVE`, `TECHNOLOGY`

### Response Schema

```typescript
{
  id: string; // Course ID
  urn: string; // Course URN
  title: string; // Course title
  thumbnail: Image[]; // Course thumbnail
  creator?: string; // Course creator
  releasedDate?: Date; // Release date
  totalDuration?: number; // Duration in seconds
}
```

---

## 8. School Search

### Query Parameters

Same as default search (keywords, page, limit, paginationToken)

### Response Schema

```typescript
{
  id: string; // School ID
  urn: string; // School URN
  name: string; // School name
  logo: Image[]; // School logo
  location?: string; // School location
  headline?: string; // School description
  membersCount?: number; // Alumni/follower count
}
```

---

## 9. Group Search

### Query Parameters

Same as default search (keywords, page, limit, paginationToken)

### Response Schema

```typescript
{
  id: string; // Group ID
  urn: string; // Group URN
  name: string; // Group name
  logo: Image[]; // Group logo
  headline?: string; // Group description
  membersCount?: number; // Member count
}
```

---

## 10. Event Search

### Query Parameters

Same as default search (keywords, page, limit, paginationToken)

### Response Schema

```typescript
{
  id: string; // Event ID
  urn: string; // Event URN
  title: string; // Event title
  date?: string; // Event date (human-readable)
  isOnline: boolean; // Online/offline flag
  images: Image[]; // Event images
  description?: string; // Event description
  attendeesCount?: number; // Attendee count
  location?: string; // Event location
  creator?: string; // Event creator
}
```

---

## Best Practices

1. **Use metadata endpoints first** to get valid filter IDs:

   ```typescript
   // Get location IDs
   GET /api/search/metadata/location?search=Seattle

   // Use in people search
   GET /api/search/people?keywords=engineer&location[]=103644278
   ```

2. **Combine multiple filters** for precise results:

   ```typescript
   GET /api/search/jobs?keywords=engineer&remoteStatus[]=REMOTE&experienceLevels[]=MID_SENIOR&datePosted=PAST_WEEK
   ```

3. **Paginate efficiently**:

   ```typescript
   // First page
   const page1 = await search({ keywords: 'AI', limit: 20 });

   // Next page using token
   const page2 = await search({
     keywords: 'AI',
     limit: 20,
     paginationToken: page1.paginationToken,
   });
   ```

4. **Handle empty results**:

   ```typescript
   if (results.length === 0) {
     // Try broader keywords, remove filters, or adjust search params
   }
   ```

5. **Language filters** - Use ISO language codes (ENGLISH, SPANISH, FRENCH, etc.)

6. **Sort strategically**:
   - Use `RECENT` for trending content
   - Use `RELEVANT` for quality matches
   - Use `TOP` for popular posts

7. **Rate limiting** - Search endpoints are resource-intensive; cache results when possible

---

## Common Use Cases

### Find Software Engineers at Microsoft in Seattle

```typescript
GET /api/search/people?keywords=software%20engineer&currentCompanies[]=1035&location[]=103644278
```

### Find Remote Senior Jobs Posted Today

```typescript
GET /api/search/jobs?keywords=senior&remoteStatus[]=REMOTE&experienceLevels[]=MID_SENIOR&datePosted=PAST_24_HOURS
```

### Find AI-Related Posts from Tech Industry

```typescript
GET /api/search/posts?keywords=artificial%20intelligence&authorIndustries[]=96&sortBy=LATEST
```

### Find Courses for Beginners

```typescript
GET /api/search/courses?keywords=python&level[]=BEGINNER&timeToComplete[]=1_3_HOURS
```

### Find Startups (1-10 employees)

```typescript
GET /api/search/companies?keywords=startup&companySizes[]=SIZE_1_10
```

---

## Notes

- **Search accuracy**: Results depend on LinkedIn's algorithm; exact matches not guaranteed
- **Filter IDs**: Use metadata endpoints to get valid IDs for location, industry, etc.
- **Pagination limits**: Maximum 1000 results per search (100 pages × 10 items)
- **Performance**: Complex multi-filter searches may be slower
- **Privacy**: Results exclude users with strict privacy settings
- **Updates**: Search index may lag behind profile updates by hours/days
