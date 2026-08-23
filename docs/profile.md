# Profiles & Enrichment

The LinkedIn Data API provides **18 profile endpoints** covering core profile data, contact information, and career enrichment. All profile endpoints follow the same identifier pattern.

> **Every profile endpoint requires one of these identifiers:** `username`, `url`, or `urn`. Provide exactly one.

## Common identifiers

| Parameter | Type | Description |
|-----------|------|-------------|
| `username` | string | LinkedIn username from the profile URL (e.g. `williamhgates`) |
| `url` | string | Full LinkedIn profile URL (e.g. `https://www.linkedin.com/in/williamhgates`) |
| `urn` | string | LinkedIn profile URN (e.g. `urn:li:fsd_profile:ACoAAA8BYqEBCGLg_vT_ca6mMEqkpp9nVffJ3hc`) |

---

## `GET /profile`

Get a full LinkedIn profile — headline, location, network size, and rich career data — to enrich a lead in a single call.

**Query Parameters**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `username` | string | one of | Profile username (e.g. `williamhgates`) |
| `url` | string | one of | Profile URL (e.g. `https://www.linkedin.com/in/williamhgates`) |
| `urn` | string | one of | Profile URN (e.g. `urn:li:fsd_profile:ACoAAA8BYqEKSGLg_via6WMEqkpp9nVffJ3S`) |

**Example Response**

```json
{
  "id": "251749025",
  "urn": "urn:li:fsd_profile:ACoAAA8BYqEKSGLg_via6WMEqkpp9nVffJ3S",
  "username": "williamhgates",
  "firstName": "Bill",
  "lastName": "Gates",
  "headline": "Chair, Gates Foundation and Founder, Breakthrough Energy",
  "createdAt": "2013-05-02T19:09:40.840Z",
  "isPremium": true,
  "isInfluencer": true,
  "isCreator": true,
  "isHiring": false,
  "isOpenToWork": false,
  "avatar": { "original": null, "display": [], "isGeneratedOrModifiedByAI": false },
  "covers": [],
  "background": { "original": null, "display": [], "isGeneratedOrModifiedByAI": false },
  "badges": "Top Voice",
  "location": {
    "countryName": "United States",
    "countryCode": "US",
    "locationName": "Seattle, Washington, United States",
    "locationShortName": "Seattle, Washington",
    "countryUrn": "urn:li:fsd_geo:103644278",
    "locationUrn": "urn:li:fsd_geo:104116203"
  },
  "network": { "totalConnections": 8, "totalFollowers": 39415030 }
}
```

---

## `GET /profile/contact`

Get a profile's contact details — email, phone, websites, messengers — to reach prospects directly without extra lookups.

**Query Parameters**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `username` | string | one of | Profile username |
| `url` | string | one of | Profile URL |
| `urn` | string | one of | Profile URN |

**Example Response**

```json
{
  "urn": "urn:li:fsd_profile:ACoAAA8BYqEKSGLg_via6WMEqkpp9nVffJ3S",
  "username": "williamhgates",
  "firstName": "Bill",
  "lastName": "Gates",
  "address": "",
  "emailAddress": null,
  "phoneNumbers": [],
  "messengers": [],
  "websites": [{ "url": "https://gatesnot.es/sourcecode-li", "category": "BLOG" }],
  "birthday": null
}
```

---

## `GET /profile/network`

Get a profile's connection and follower counts to gauge their influence and reach at a glance.

**Query Parameters**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `username` | string | one of | Profile username |
| `url` | string | one of | Profile URL |
| `urn` | string | one of | Profile URN |

**Example Response**

```json
{
  "totalConnections": 8,
  "totalFollowers": 39415030
}
```

---

## `GET /profile/experiences`

Get a profile's work history — roles, companies, and dates — to assess a candidate or prospect's background quickly.

**Query Parameters**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `username` | string | one of | Profile username |
| `url` | string | one of | Profile URL |
| `urn` | string | one of | Profile URN |
| `page` | integer | optional | Page number, defaults to 1 |
| `limit` | integer | optional | Results per page |
| `paginationToken` | string | optional | Token from previous response for next page |
| `cursor` | string | optional | Pagination cursor. Leave empty for first page |

**Example Response**

```json
{
  "data": [
    {
      "companyName": "Gates Foundation",
      "companyUrn": "urn:li:fs_company:8736",
      "totalDuration": "26 yrs",
      "experiences": {
        "data": [
          {
            "title": "Co-chair",
            "employmentType": "Full-time",
            "startDate": { "month": null, "year": 2000, "day": null },
            "endDate": null,
            "duration": "26 yrs",
            "location": "Seattle",
            "locationType": "Hybrid"
          }
        ],
        "hasMore": false
      }
    }
  ],
  "pagination": { "hasMore": false, "limit": 10, "page": 1 }
}
```

---

## `GET /profile/educations`

Get education history — schools, degrees, and fields of study — to verify credentials and segment by background.

**Query Parameters**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `username` | string | one of | Profile username |
| `url` | string | one of | Profile URL |
| `urn` | string | one of | Profile URN |
| `page` | integer | optional | Page number |
| `limit` | integer | optional | Results per page |
| `paginationToken` | string | optional | Next-page token |
| `cursor` | string | optional | Pagination cursor |

**Example Response**

```json
{
  "data": [
    {
      "schoolName": "Harvard University",
      "schoolUrn": "urn:li:fs_school:12345",
      "degree": "Bachelor's degree",
      "fieldOfStudy": "Computer Science",
      "startDate": { "month": 9, "year": 2008, "day": null },
      "endDate": { "month": 6, "year": 2012, "day": null },
      "grade": "3.8",
      "skills": { "data": ["Algorithms"], "hasMore": false }
    }
  ],
  "pagination": { "hasMore": false, "limit": 10, "page": 1 }
}
```

---

## `GET /profile/skills`

Get a profile's skills and endorsements to match candidates or prospects to your exact needs.

**Query Parameters**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `username` | string | one of | Profile username |
| `url` | string | one of | Profile URL |
| `urn` | string | one of | Profile URN |
| `page` | integer | optional | Page number |
| `limit` | integer | optional | Results per page |
| `paginationToken` | string | optional | Next-page token |
| `cursor` | string | optional | Pagination cursor |

**Example Response**

```json
{
  "data": ["Go", "Kubernetes", "TypeScript"],
  "pagination": { "hasMore": false, "limit": 10, "page": 1 }
}
```

---

## `GET /profile/languages`

Get a profile's languages and proficiency to understand their global reach and fit for international roles.

**Query Parameters** — same `username`/`url`/`urn` + pagination.

**Example Response**

```json
{
  "data": [{ "language": "English", "proficiency": "Native or bilingual" }],
  "pagination": { "hasMore": false, "limit": 10, "page": 1 }
}
```

---

## `GET /profile/licenses`

Get certifications and licenses — with issuing organization and dates — to verify qualifications.

**Query Parameters** — same `username`/`url`/`urn` + pagination.

**Example Response**

```json
{
  "data": [
    {
      "name": "AWS Certified Solutions Architect",
      "issuingOrganization": "Amazon Web Services",
      "issuedDate": { "month": 11, "year": 2022, "day": null },
      "credentialId": "ABCDE12345",
      "credentialUrl": "https://aws.amazon.com/verification"
    }
  ],
  "pagination": { "hasMore": false, "limit": 10, "page": 1 }
}
```

---

## `GET /profile/projects`

Get a profile's projects and contributions to showcase hands-on work beyond the standard resume.

**Example Response**

```json
{
  "data": [
    {
      "name": "Open source CLI",
      "description": "A CLI tool",
      "associatedWith": "Acme Corp",
      "startDate": { "month": 1, "year": 2023, "day": null },
      "skills": { "data": ["Go"], "hasMore": false }
    }
  ],
  "pagination": { "hasMore": false, "limit": 10, "page": 1 }
}
```

---

## `GET /profile/publications`

Get publications and research papers to identify thought leaders and subject-matter experts.

**Example Response**

```json
{
  "data": [
    {
      "title": "Scaling GraphQL",
      "publisher": "ACM",
      "url": "https://doi.org/...",
      "date": { "month": 3, "year": 2022, "day": null }
    }
  ],
  "pagination": { "hasMore": false, "limit": 10, "page": 1 }
}
```

---

## `GET /profile/patents`

Get a profile's patents and intellectual property to find innovators and assess technical depth.

**Example Response**

```json
{
  "data": [
    {
      "title": "Distributed cache system",
      "patentNumber": "US12345678B2",
      "status": "issued",
      "date": { "month": 5, "year": 2020, "day": null },
      "url": "https://patents.google.com/..."
    }
  ],
  "pagination": { "hasMore": false, "limit": 10, "page": 1 }
}
```

---

## `GET /profile/honors`

Get honors, awards, and achievements to surface top performers and high-achieving candidates.

**Example Response**

```json
{
  "data": [
    {
      "title": "Dean's List",
      "associatedWith": "Stanford University",
      "issuer": "Stanford",
      "issuerDate": { "month": 6, "year": 2011, "day": null }
    }
  ],
  "pagination": { "hasMore": false, "limit": 10, "page": 1 }
}
```

---

## `GET /profile/volunteers`

Get volunteer experience and causes to understand values and community involvement.

**Example Response**

```json
{
  "data": [
    {
      "organizationName": "Red Cross",
      "role": "Volunteer",
      "cause": "Social Services",
      "startDate": { "month": 1, "year": 2019, "day": null },
      "duration": "1 yr"
    }
  ],
  "pagination": { "hasMore": false, "limit": 10, "page": 1 }
}
```

---

## `GET /profile/organizations`

Get a profile's organizations and positions held to understand memberships and leadership roles.

**Example Response**

```json
{
  "data": [
    {
      "name": "Red Cross",
      "positionHeld": "Volunteer",
      "startDate": { "month": 1, "year": 2019, "day": null },
      "description": "Disaster relief"
    }
  ],
  "pagination": { "hasMore": false, "limit": 10, "page": 1 }
}
```

---

## `GET /profile/courses`

Get courses and certifications to understand a profile's ongoing learning and upskilling.

**Example Response**

```json
{
  "data": [
    {
      "name": "Machine Learning",
      "courseNumber": "CS229",
      "associatedWith": "Stanford University"
    }
  ],
  "pagination": { "hasMore": false, "limit": 10, "page": 1 }
}
```

---

## `GET /profile/test-scores`

Get test scores (TOEFL, IELTS, GRE, etc.) to verify language and academic qualifications.

**Example Response**

```json
{
  "data": [
    {
      "title": "GRE",
      "score": "320",
      "associatedWith": "Stanford University",
      "testDate": { "month": 11, "year": 2007, "day": null }
    }
  ],
  "pagination": { "hasMore": false, "limit": 10, "page": 1 }
}
```

---

## `GET /profile/additional-summary`

Get a profile's complete additional summary — about, experiences, education, skills, and more — in one response.

**Example Response**

```json
{
  "about": "Full-stack engineer...",
  "languages": { "data": [{ "language": "English", "proficiency": "Native or bilingual" }], "hasMore": false },
  "experiences": { "data": [], "hasMore": false },
  "educations": { "data": [], "hasMore": false },
  "licensesAndCertifications": { "data": [], "hasMore": false },
  "honorsAndAwards": { "data": [], "hasMore": false },
  "organizations": { "data": [], "hasMore": false },
  "testScores": { "data": [], "hasMore": false },
  "patents": { "data": [], "hasMore": false },
  "projects": { "data": [], "hasMore": false },
  "courses": { "data": [], "hasMore": false },
  "volunteerExperiences": { "data": [], "hasMore": false },
  "volunteerCauses": ["Education"]
}
```

---

## `GET /profile/save`

Save a LinkedIn profile as a PDF for archiving, records, or offline reference.

> **Response:** Binary PDF download, not JSON. Returns `Content-Type: application/pdf` with header `X-DOWNLOAD-FILENAME`.

---

## Best Practices

1. **Provide exactly one identifier** — `username`, `url`, or `urn`. The API normalizes internally.
2. **Handle nullable fields** — LinkedIn data varies by privacy settings. Check for null/empty before rendering.
3. **Contact info is often private** — `emailAddress`, `phoneNumbers`, and `birthday` are frequently empty or null.
4. **Cache image URLs** — image URLs include `expiredAt` timestamps; re-fetch for fresh URLs.
5. **Paginate list endpoints** — use `page`/`limit`, or the `paginationToken`/`cursor` returned in responses.
