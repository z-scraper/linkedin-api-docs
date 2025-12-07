# Profile Enrichment API Documentation

Access comprehensive profile details including experiences, education, licenses, publications, projects, volunteer work, and more.

> ⚠️ **Note**: Enrichment data availability depends on user privacy settings and what they've added to their profile. Most sections are optional and may be empty. Only fields listed as **Core** should be treated as always present.

---

## Query Parameters

### Profile Enrichment

| Field      | Type   | Required       | Description               | Example                                                        |
| ---------- | ------ | -------------- | ------------------------- | -------------------------------------------------------------- |
| `username` | string | One required\* | LinkedIn username         | `"williamhgates"`                                              |
| `url`      | string | One required\* | Full LinkedIn profile URL | `"https://www.linkedin.com/in/williamhgates/"`                 |
| `urn`      | string | One required\* | Profile URN               | `"urn:li:fsd_profile:ACoAAA8BYqEBCGLg_vT_ca6mMEqkpp9nVffJ3hc"` |
| `page`     | number | No             | Page number (default: 1)  | `1`                                                            |
| `limit`    | number | No             | Items per page (max: 50)  | `10`                                                           |

\* **Exactly one** of these identifiers must be provided.

---

## Response Schema

### Additional Summary (`IExtractedProfileAdditionalSummary`)

**Core Fields**:

```typescript
{
  about: string; // Profile "About" section
}
```

**Optional Sections** (all may be absent):

```typescript
{
  languages?: { data: Language[], hasMore: boolean };
  publications?: { data: Publication[], hasMore: boolean };
  experiences?: { data: Experience[], hasMore: boolean };
  educations?: { data: Education[], hasMore: boolean };
  licensesAndCertifications?: { data: Certification[], hasMore: boolean };
  honorsAndAwards?: { data: Award[], hasMore: boolean };
  organizations?: { data: Organization[], hasMore: boolean };
  testScores?: { data: TestScore[], hasMore: boolean };
  patents?: { data: Patent[], hasMore: boolean };
  projects?: { data: Project[], hasMore: boolean };
  courses?: { data: Course[], hasMore: boolean };
  volunteerExperiences?: { data: VolunteerExperience[], hasMore: boolean };
  volunteerCauses?: string[];
}
```

---

## Detailed Field Schemas

### Language

```typescript
{
  language: string; // Language name
  proficiency?: string; // Proficiency level
}
```

**Proficiency Levels**:

- Elementary proficiency
- Limited working proficiency
- Professional working proficiency
- Full professional proficiency
- Native or bilingual proficiency

---

### Publication

```typescript
{
  title: string; // Publication title
  publisher?: string; // Publisher name
  url?: string; // Link to publication
  description?: string; // Publication description
  date?: {
    month: number | null;
    year: number;
    day: number | null;
  };
}
```

---

### Experience

**Normal Experience**:

```typescript
{
  title: string; // Job title
  employmentType?: string; // e.g., "Full-time", "Part-time", "Contract"
  companyName?: string; // Company name
  companyUrn?: string; // Company URN
  companyLogo?: Image[]; // Company logo (multiple resolutions)
  startDate?: Date; // Start date
  endDate?: Date; // End date (null if current)
  duration?: string; // e.g., "2 yrs 3 mos"
  location?: string; // Work location
  locationType?: string; // e.g., "On-site", "Remote", "Hybrid"
  description?: string; // Job description
  skills?: { data: string[], hasMore: boolean }; // Skills used
  medias?: Media[]; // Attachments (images, videos, docs)
  headline?: string; // Experience headline
  jobSource?: string; // Job source identifier
}
```

**Experience Group** (multiple roles at same company):

```typescript
{
  companyName: string; // Company name
  companyUrn?: string; // Company URN
  companyLogo?: Image[]; // Company logo
  totalDuration?: string; // Total time at company
  experiences: Experience[]; // Individual roles
}
```

**Employment Types**:

- Full-time
- Part-time
- Self-employed
- Freelance
- Contract
- Internship
- Apprenticeship
- Seasonal

---

### Education

```typescript
{
  schoolName: string; // School/university name
  schoolUrn?: string; // School URN
  schoolLogo?: Image[]; // School logo
  degree?: string; // Degree type (e.g., "Bachelor's degree")
  fieldOfStudy?: string; // Major/field
  rawDegreeAndField?: string; // Combined degree and field text
  startDate?: Date; // Start date
  endDate?: Date; // End date
  grade?: string; // GPA or grade
  activitiesOrSocieties?: string; // Extracurricular activities
  description?: string; // Education description
  medias?: Media[]; // Attachments
  skills?: { data: string[], hasMore: boolean }; // Skills learned
}
```

**Common Degrees**:

- Bachelor's degree
- Master's degree
- Doctor of Philosophy (PhD)
- Master of Business Administration (MBA)
- Associate's degree
- High School Diploma

---

### License/Certification

```typescript
{
  name: string; // Certification name
  issuingOrganization?: string; // Issuer name
  issuingOrganizationUrn?: string; // Issuer URN
  issuingOrganizationLogo?: Image[]; // Issuer logo
  issuedDate?: Date; // Issue date
  expirationDate?: Date; // Expiration date (null if no expiry)
  credentialId?: string; // Certificate ID
  credentialUrl?: string; // Verification URL
  medias?: Media[]; // Certificate images/PDFs
  skills?: { data: string[], hasMore: boolean }; // Related skills
}
```

---

### Honor/Award

```typescript
{
  title: string; // Award title
  associatedWith?: string; // Associated organization/entity
  associatedUrn?: string; // Associated URN
  associatedLogo?: Image[]; // Associated logo
  issuer?: string; // Award issuer
  issuerDate?: Date; // Award date
  description?: string; // Award description
  medias?: Media[]; // Award images/documents
}
```

---

### Organization

```typescript
{
  name: string; // Organization name
  positionHeld?: string; // Role in organization
  associatedWith?: string; // Associated entity
  associatedUrn?: string; // Associated URN
  associatedLogo?: Image[]; // Associated logo
  startDate?: Date; // Start date
  endDate?: Date; // End date (null if current)
  description?: string; // Description of involvement
}
```

---

### Test Score

```typescript
{
  title: string; // Test name
  score: string; // Test score/result
  associatedWith?: string; // Associated organization
  associatedUrn?: string; // Associated URN
  associatedLogo?: Image[]; // Associated logo
  testDate?: Date; // Test date
  description?: string; // Additional details
}
```

**Common Tests**:

- TOEFL
- IELTS
- GRE
- GMAT
- SAT
- ACT

---

### Patent

```typescript
{
  title: string; // Patent title
  patentNumber: string; // Patent number
  status?: "issued" | "pending"; // Patent status
  date?: Date; // Filing or issue date
  url?: string; // Patent office URL
  description?: string; // Patent description
  medias?: Media[]; // Patent documents/diagrams
  skills?: { data: string[], hasMore: boolean }; // Related skills
}
```

---

### Project

```typescript
{
  name: string; // Project name
  description?: string; // Project description
  startDate?: Date; // Start date
  endDate?: Date; // End date (null if ongoing)
  associatedWith?: string; // Associated organization
  associatedUrn?: string; // Associated URN
  associatedLogo?: Image[]; // Associated logo
  medias?: Media[]; // Project images/documents
  skills?: { data: string[], hasMore: boolean }; // Skills used
}
```

---

### Course

```typescript
{
  name: string; // Course name
  courseNumber?: string; // Course code
  associatedWith?: string; // Institution name
  associatedUrn?: string; // Institution URN
  associatedLogo?: Image[]; // Institution logo
  skills?: { data: string[], hasMore: boolean }; // Skills learned
}
```

---

### Volunteer Experience

```typescript
{
  organizationName: string; // Organization name
  role: string; // Volunteer role
  organizationUrn?: string; // Organization URN
  organizationLogo?: Image[]; // Organization logo
  cause?: string; // Cause/focus area
  startDate?: Date; // Start date
  endDate?: Date; // End date (null if current)
  duration?: string; // e.g., "2 yrs 5 mos"
  description?: string; // Description of work
  medias?: Media[]; // Images/documents
}
```

**Common Causes**:

- Social Services
- Education
- Environment
- Health
- Arts and Culture
- Animal Welfare
- Human Rights
- Disaster and Humanitarian Relief

---

## Common Data Structures

### Date Object

```typescript
{
  month: number | null; // 1-12 or null
  year: number; // Full year (e.g., 2025)
  day: number | null; // 1-31 or null
}
```

### Image Object

```typescript
{
  height: number; // Image height in pixels
  width: number; // Image width in pixels
  url: string; // Image URL
  expiredAt: string; // URL expiration timestamp
}
```

### Media Object

```typescript
{
  title?: string; // Media title
  data: Image[]; // Media files (multiple resolutions)
}
```

---

## Field Descriptions

### About Section

- **about**: Full "About" section from profile (can be multiple paragraphs, up to ~2600 characters)

### hasMore Flag

- Present on all list sections
- `true` indicates more items exist than returned
- Use pagination to retrieve additional items

### Skills Lists

- Skills are returned with `{ data: string[], hasMore: boolean }`
- Common in experiences, education, certifications, projects, courses
- Skills are user-tagged or inferred by LinkedIn

### Experience Groups

- When user has multiple roles at same company, LinkedIn groups them
- Group shows company info once, with array of individual experiences
- `totalDuration` shows total time at company across all roles

### Date Handling

- All dates use `{ month, year, day }` structure
- `month` and `day` can be `null` (year-only precision)
- `endDate` is `null` for current roles/positions

### Image Expiration

- All image URLs include `expiredAt` timestamp
- URLs typically expire after 30-90 days
- Re-fetch data before expiration to get fresh URLs

---

## Example Response

```json
{
  "about": "Chair of the Gates Foundation. Founder of Breakthrough Energy. Co-founder of Microsoft. Voracious reader. Avid traveler. Active blogger.",
  "languages": {
    "data": [
      {
        "language": "English",
        "proficiency": "Native or bilingual proficiency"
      }
    ],
    "hasMore": false
  },
  "experiences": {
    "data": [
      {
        "title": "Co-chair",
        "companyName": "Gates Foundation",
        "companyUrn": "urn:li:fsd_company:8736",
        "companyLogo": [
          {
            "height": 200,
            "width": 200,
            "url": "https://media.licdn.com/dms/image/...",
            "expiredAt": "2025-12-25T00:00:00.000Z"
          }
        ],
        "startDate": {
          "month": null,
          "year": 2000,
          "day": null
        },
        "endDate": null,
        "duration": "26 yrs"
      },
      {
        "companyName": "Microsoft",
        "companyUrn": "urn:li:fsd_company:1035",
        "totalDuration": "33 yrs",
        "experiences": [
          {
            "title": "Founder",
            "startDate": { "month": null, "year": 1975, "day": null },
            "endDate": { "month": null, "year": 2008, "day": null },
            "duration": "33 yrs"
          }
        ]
      }
    ],
    "hasMore": false
  },
  "educations": {
    "data": [
      {
        "schoolName": "Harvard University",
        "schoolUrn": "urn:li:fsd_company:1646",
        "startDate": { "month": null, "year": 1973, "day": null },
        "endDate": { "month": null, "year": 1975, "day": null },
        "schoolLogo": [...]
      }
    ],
    "hasMore": false
  },
  "licensesAndCertifications": {
    "data": [],
    "hasMore": false
  },
  "publications": {
    "data": [
      {
        "title": "How to Avoid a Climate Disaster",
        "publisher": "Knopf",
        "date": { "month": 2, "year": 2021, "day": null },
        "url": "https://www.gatesnotes.com/books"
      }
    ],
    "hasMore": false
  },
  "volunteerCauses": [
    "Education",
    "Health",
    "Poverty Alleviation"
  ]
}
```

---

## Best Practices

1. **Check hasMore flag** for pagination:

   ```typescript
   if (data.experiences?.hasMore) {
     // Fetch next page
   }
   ```

2. **Handle missing sections gracefully**:

   ```typescript
   const experiences = data.experiences?.data || [];
   const educations = data.educations?.data || [];
   ```

3. **Detect experience groups**:

   ```typescript
   if ('experiences' in exp && Array.isArray(exp.experiences)) {
     // This is a grouped experience
     console.log(`${exp.totalDuration} at ${exp.companyName}`);
   } else {
     // This is a single experience
     console.log(`${exp.title} at ${exp.companyName}`);
   }
   ```

4. **Format dates consistently**:

   ```typescript
   function formatDate(date?: Date): string {
     if (!date) return 'Present';
     const { month, year } = date;
     if (month) {
       return new Date(year, month - 1).toLocaleDateString('en-US', {
         month: 'short',
         year: 'numeric',
       });
     }
     return year.toString();
   }
   ```

5. **Parse duration strings** - Format is always "{years} yr(s) {months} mo(s)"

6. **Skills pagination** - When `skills.hasMore` is true, make additional requests to get full list

7. **Media handling** - Always check for expired URLs before displaying

8. **Employment type normalization** - LinkedIn uses various formats; normalize for consistent UI

---

## Common Use Cases

### Get Full Profile Enrichment

```typescript
GET /api/profile/enrichment?username=williamhgates&limit=50
```

### Extract Work History Only

```typescript
const enrichment = await getEnrichment(username);
const workHistory = enrichment.experiences?.data || [];
```

### Find Certifications

```typescript
const certs = enrichment.licensesAndCertifications?.data || [];
const activeCerts = certs.filter(
  (c) =>
    !c.expirationDate || new Date(c.expirationDate.year, c.expirationDate.month - 1) > new Date()
);
```

### Build Skills List

```typescript
const allSkills = new Set<string>();
enrichment.experiences?.data.forEach((exp) => {
  exp.skills?.data.forEach((skill) => allSkills.add(skill));
});
```

### Display Current Position

```typescript
const currentRole = enrichment.experiences?.data.find((exp) => !exp.endDate);
if (currentRole) {
  console.log(`${currentRole.title} at ${currentRole.companyName}`);
}
```

### Calculate Total Experience

```typescript
function calculateYearsOfExperience(experiences: Experience[]): number {
  const totalMonths = experiences.reduce((sum, exp) => {
    if (exp.startDate) {
      const end = exp.endDate || {
        year: new Date().getFullYear(),
        month: new Date().getMonth() + 1,
      };
      const months =
        (end.year - exp.startDate.year) * 12 + (end.month || 0) - (exp.startDate.month || 0);
      return sum + months;
    }
    return sum;
  }, 0);
  return Math.floor(totalMonths / 12);
}
```

### Find Alumni Network

```typescript
const schools = enrichment.educations?.data.map((edu) => edu.schoolUrn).filter(Boolean);
// Use schools to find other profiles with same education
```

---

## Notes

- **Pagination**: Use `page` and `limit` to control response size (max 50 items per section)
- **Performance**: Enrichment endpoint is slower than basic profile; cache aggressively
- **Privacy**: Some sections may be hidden based on user's privacy settings
- **Completeness**: Most profiles have limited data; only experiences and education are common
- **Updates**: Profiles change frequently; consider refresh strategy based on use case
