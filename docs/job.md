# Job API Documentation

Access detailed LinkedIn job posting information including descriptions, requirements, company details, and application statistics.

> ⚠️ **Note**: Many job fields are optional and depend on poster preferences, job type, and company settings. Only fields listed as **Core** should be treated as always present.

---

## Query Parameters

### Job Detail

| Field | Type   | Required | Description     | Example                              |
| ----- | ------ | -------- | --------------- | ------------------------------------ |
| `urn` | string | **Yes**  | Job posting URN | `"urn:li:fsd_jobPosting:4336392624"` |

---

## Response Schema

### Job Detail (`IExtractedJob`)

**Core Fields**:

```typescript
{
  id: string;              // Job ID
  urn: string;             // Job URN
  title: string;           // Job title
  description: string;     // Full job description (HTML/markdown)
  company: {               // Company information
    name: string;
    logo: Image[];
  };
  createdAt: string;       // Job posted date (ISO 8601)
  listedAt: string;        // Job listed date (ISO 8601)
}
```

**Optional Fields**:

```typescript
{
  closedAt?: string;           // Application close date
  expiredAt?: string;          // Job expiration date
  location?: string;           // Job location
  employmentType?: string;     // e.g., "Full-time", "Part-time", "Contract"
  workplaceType?: string;      // e.g., "Remote", "On-site", "Hybrid"
  salary?: {                   // Salary information
    max: number;
    min: number;
    code: string;              // Currency code (e.g., "USD")
    period: string;            // e.g., "YEARLY", "HOURLY"
  };
  totalViews?: number;         // Job view count
  totalApplies?: number;       // Application count
  industries?: string;         // Industry tags (comma-separated)
  jobFunctions?: string;       // Job function categories (comma-separated)
  isRemote?: boolean;          // Remote work flag
  isThirdPartySourced?: boolean; // External job board flag
  sourceDomain?: string;       // Source domain (e.g., "careers.microsoft.com")
  benefits?: string[];         // Benefits list
  skills?: string[];           // Required/preferred skills
  company?: {                  // Extended company info
    id?: string;
    urn?: string;
    username?: string;
  };
}
```

---

## Field Descriptions

### Core Fields

- **id**: Numeric job identifier
- **urn**: Full LinkedIn URN (`urn:li:fsd_jobPosting:{id}`)
- **title**: Job title as posted
- **description**: Full job description including requirements, responsibilities, qualifications
- **company.name**: Hiring company name
- **createdAt**: When job was created in LinkedIn system
- **listedAt**: When job became publicly visible

### Optional Fields

- **closedAt**: Date when applications close (if specified by poster)
- **expiredAt**: Date when job listing expires/is removed
- **employmentType**: Contract type classification
- **workplaceType**: Work arrangement (Remote/On-site/Hybrid)
- **salary**: Present only when company discloses compensation
  - `max/min`: Salary range boundaries
  - `code`: Currency (USD, EUR, GBP, etc.)
  - `period`: Payment frequency (YEARLY, HOURLY, MONTHLY)
- **totalViews**: Public view counter (may be hidden)
- **totalApplies**: Application counter (may be hidden)
- **industries**: Comma-separated industry tags
- **jobFunctions**: Comma-separated function areas
- **isRemote**: Quick remote work indicator
- **isThirdPartySourced**: `true` if job originates from external ATS
- **sourceDomain**: Original posting domain for third-party jobs
- **benefits**: Array of benefit offerings (e.g., "Health insurance", "401k")
- **skills**: Array of required/preferred skills extracted from description

---

## Example Response

```json
{
  "id": "4336392624",
  "urn": "urn:li:fsd_jobPosting:4336392624",
  "title": "[HN] Senior Software Engineer (Backend)",
  "description": "Level up your career with Garena! At Garena, we're on a mission to redefine gaming...",
  "company": {
    "name": "Garena",
    "logo": [
      {
        "height": 200,
        "width": 200,
        "url": "https://media.licdn.com/dms/image/.../company-logo_200_200/...",
        "expiredAt": "2025-12-25T00:00:00.000Z"
      }
    ],
    "id": "13678254",
    "urn": "urn:li:fsd_company:13678254",
    "username": "garena"
  },
  "createdAt": "2025-11-17T05:48:33.000Z",
  "listedAt": "2025-11-17T05:48:34.000Z",
  "expiredAt": "2025-12-17T06:02:11.000Z",
  "location": "Hanoi, Hanoi, Vietnam",
  "employmentType": "Full-time",
  "totalViews": 1234,
  "isThirdPartySourced": false,
  "totalApplies": 56,
  "isRemote": false,
  "jobFunctions": "Engineering, Information Technology",
  "benefits": [],
  "industries": "Entertainment Providers",
  "sourceDomain": "careers.garena.com",
  "skills": [
    "Back-End Web Development",
    "HTML",
    "JavaScript",
    "Python (Programming Language)",
    "Computer Science",
    "HTTP",
    "Network Protocols",
    "Requirements Analysis",
    "TCP",
    "XML"
  ]
}
```

---

## Best Practices

1. **Always check optional fields**:

   ```typescript
   const salary = job.salary
     ? `$${job.salary.min}-${job.salary.max} ${job.salary.code}`
     : 'Not disclosed';
   ```

2. **Parse skills and industries arrays** - Split comma-separated strings if needed:

   ```typescript
   const industries = job.industries?.split(', ') || [];
   ```

3. **Handle missing metrics gracefully** - `totalViews` and `totalApplies` may be 0 or undefined

4. **Check expiration dates** - Compare `expiredAt` with current date to filter active jobs

5. **Third-party jobs** - When `isThirdPartySourced` is true, direct users to `sourceDomain`

6. **Remote work filtering** - Use `isRemote` for quick filtering, but also check `workplaceType` for Hybrid

7. **Company links** - Use `company.username` or `company.id` to link to company profile endpoint

8. **Description formatting** - Job description may contain HTML/markdown; sanitize before displaying

---

## Common Use Cases

### Get Job Details

```typescript
GET /api/job/detail?urn=urn:li:fsd_jobPosting:4336392624
```

### Extract Job ID from URL

```typescript
// From: https://www.linkedin.com/jobs/view/4336392624
const jobId = "4336392624";
const jobUrn = `urn:li:fsd_jobPosting:${jobId}`;
GET /api/job/detail?urn=${jobUrn}
```

### Check If Job Still Active

```typescript
const job = await getJobDetail(urn);
const isExpired = job.expiredAt && new Date(job.expiredAt) < new Date();
```

### Display Remote Jobs

```typescript
if (job.isRemote || job.workplaceType === 'Remote') {
  // Show remote badge
}
```
