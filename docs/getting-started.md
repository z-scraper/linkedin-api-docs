# Getting Started

This guide covers the essentials to start using the LinkedIn Data API effectively.

👉 **[Subscribe on RapidAPI](https://rapidapi.com/zscraper/api/linkedin-data-api8)** → grab your API key → call any endpoint. Free tier available.

---

## What is this API?

This API provides structured access to LinkedIn profile data, company information, job postings, and search capabilities. It's designed for:

- **Lead enrichment workflows** – add professional context to CRM records
- **Recruiting operations** – search, evaluate, and track candidates
- **Sales intelligence** – research accounts and decision-makers
- **Market research** – analyze hiring trends, company growth, industry shifts

**This is not a generic web scraper.** It's a purpose-built data layer for professional workflows that respect LinkedIn's data and privacy boundaries.

---

## Core Concepts

### Identifiers

Most resources can be accessed via:

- **Username** – the URL slug (e.g., `williamhgates` from `linkedin.com/in/williamhgates`)
- **Profile URL** – the full LinkedIn URL
- **URN** – LinkedIn's internal identifier (useful for API operations)

Use whichever you have. The API normalizes them internally.

### Field Availability

LinkedIn data varies by:

- **User privacy settings** – some users hide contact info, location, or work history
- **Profile completeness** – not all users fill out every section
- **Connection status** – 1st-degree connections may reveal more data

**Always handle missing/null fields gracefully.** See the **Privacy-Dependent Fields** section in each endpoint doc.

### Rate Limits

The API enforces rate limits to ensure reliability:

- Respect `Retry-After` headers when you hit limits
- Cache responses when possible (profile data doesn't change every second)
- Use batch endpoints when available (coming soon)

Exact limits depend on your plan. Contact support for details.

---

## Authentication

Authentication details depend on your deployment. Common patterns:

- **API key** – pass via `Authorization: Bearer <token>` header
- **OAuth** – use standard OAuth 2.0 flows for user-scoped access

Check your API documentation or contact your provider for specifics.

---

## Making Your First Request

### 1. Get a profile by username

```bash
GET /profile?username=williamhgates
```

**Response** includes:
- Name, headline, location
- Profile picture
- Network stats (connections, followers)
- Privacy-dependent fields (birthday, contact info)

See **[profile.md](./profile.md)** for full field details.

### 2. Get detailed work history

```bash
GET /profile/experiences?username=williamhgates
```

**Response** includes:
- Full work experience (company, title, duration)
- Education history
- Certifications, awards, projects
- Skills, publications, volunteer work

See **[profile-enrichment.md](./profile-enrichment.md)** for full schema.

### 3. Search for people

```bash
GET /search/people?keywords=software%20engineer&location=San%20Francisco
```

**Response** includes:
- Matching profiles (name, headline, avatar)
- Pagination tokens for next page
- Metadata about result count

See **[search.md](./search.md)** for all search filters.

---

## Common Patterns

### Handle missing data

LinkedIn profiles vary. Always provide fallbacks:

```typescript
const location = profile.location?.locationName || 'Location not specified';
const email = profile.contactInfo?.emailAddress || 'Not publicly available';
```

### Check privacy flags

Some fields indicate data availability:

```typescript
if (profile.privacySettings?.isProfilePublic) {
  // More data likely available
}
```

### Use URNs for API operations

Once you have a profile, store the URN for future lookups:

```typescript
// First lookup by username
const profile = await getProfile({ username: 'williamhgates' });

// Cache the URN for faster future lookups
const urn = profile.urn;
```

### Cache image URLs carefully

All image URLs include expiration timestamps:

```typescript
const avatar = profile.avatar.display[0];
console.log(avatar.expiredAt); // "2025-12-25T00:00:00.000Z"

// Re-fetch profile data before expiration to get fresh URLs
```

---

## Error Handling

The API returns standard HTTP status codes:

- **200** – Success
- **400** – Bad request (check query parameters)
- **401** – Unauthorized (check authentication)
- **404** – Resource not found (profile may not exist or be private)
- **429** – Rate limit exceeded (respect `Retry-After` header)
- **500** – Server error (retry with exponential backoff)

---

## Next Steps

- **[Use Case Guides](./use-cases/)** – see how to combine endpoints for real workflows
- **[Endpoint Reference](./)** – detailed field documentation for each endpoint
- **[Best Practices](#)** (coming soon) – optimization, caching, error handling strategies

---

## Need Help?

- **Documentation issues** – open an Issue in this repo
- **API issues** – contact your API provider
- **Feature requests** – check with your provider about roadmap priorities
