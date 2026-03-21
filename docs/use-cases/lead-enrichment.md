# Lead Enrichment

Enrich CRM records, prospect lists, and contact databases with professional LinkedIn data.

---

## Use Case Overview

You have a list of leads (names, emails, company names) and want to:

1. Find their LinkedIn profiles
2. Extract professional context (current role, company, location, work history)
3. Enrich your CRM or database with this data
4. Identify decision-makers, job changes, or engagement signals

**Common scenarios:**
- Sales teams enriching inbound leads
- Marketing teams building targeted lists
- Account managers researching prospects before outreach
- RevOps teams filling missing CRM fields

---

## Recommended Workflow

### Step 1: Find the Profile

**If you have a LinkedIn URL:**

```bash
GET /api/profile?url=https://www.linkedin.com/in/williamhgates/
```

**If you have a name + company:**

```bash
GET /api/search/people?keywords=Bill+Gates&currentCompanies[]=1035
```

Filter results by matching name/company to your lead data.

**Response includes:**
- Profile URN (for future lookups)
- Username (for profile URLs)
- Name, headline, location
- Network size (connections, followers)

See **[search.md](../search.md)** and **[profile.md](../profile.md)**.

---

### Step 2: Get Current Role & Company

The basic profile response includes:

```json
{
  "firstName": "Bill",
  "lastName": "Gates",
  "headline": "Chair, Gates Foundation and Founder, Breakthrough Energy",
  "location": {
    "locationShortName": "Seattle, Washington",
    "countryCode": "US"
  }
}
```

**For detailed work history, call the enrichment endpoint:**

```bash
GET /api/profile/enrichment?username=williamhgates
```

**Response includes:**
- Current position (title, company, duration)
- Past roles (useful for career progression context)
- Education (for ICP matching or alma mater outreach)

See **[profile-enrichment.md](../profile-enrichment.md)**.

---

### Step 3: Extract Enrichment Fields

**Recommended fields for CRM enrichment:**

| CRM Field | API Field | Endpoint | Notes |
|-----------|-----------|----------|-------|
| LinkedIn URL | `username` → construct URL | `/profile` | `linkedin.com/in/{username}` |
| Current Title | `enrichment.experiences[0].title` | `/profile/enrichment` | First experience where `endDate` is null |
| Current Company | `enrichment.experiences[0].companyName` | `/profile/enrichment` | Same as above |
| Location | `location.locationShortName` | `/profile` | May be null for privacy |
| Industry | `enrichment.experiences[0].companyName` → company lookup | `/company` | Lookup company for industry |
| Years of Experience | Calculate from `experiences` | `/profile/enrichment` | Sum durations |
| Education | `enrichment.educations[0].schoolName` | `/profile/enrichment` | Most recent |
| Connections | `network.totalConnections` | `/profile` | Rough seniority signal |

---

### Step 4: Handle Missing Data

Not all profiles have complete data. Fallback strategies:

**Missing current role:**

```typescript
const currentRole = enrichment.experiences?.data.find(exp => !exp.endDate);
const title = currentRole?.title || profile.headline.split(' at ')[0] || 'Unknown';
```

**Missing location:**

```typescript
const location = profile.location?.locationShortName || 'Unknown';
```

**Missing work history:**

Some users don't fill out experiences. In this case:
- Use the `headline` field (often contains role + company)
- Mark the lead as "incomplete profile" in your CRM

---

## Example: Full Enrichment Flow

```typescript
async function enrichLead(lead: { name: string; linkedInUrl?: string; email?: string }) {
  // Step 1: Get profile
  let profile;
  if (lead.linkedInUrl) {
    const username = extractUsername(lead.linkedInUrl);
    profile = await getProfile({ username });
  } else {
    // Search by name
    const results = await searchPeople({ keywords: lead.name, limit: 5 });
    profile = results[0]; // Manual verification recommended
  }

  // Step 2: Get enrichment data
  const enrichment = await getProfileEnrichment({ username: profile.username });

  // Step 3: Extract current role
  const currentRole = enrichment.experiences?.data.find(exp => !exp.endDate);

  // Step 4: Return enrichment payload
  return {
    linkedInUrl: `https://linkedin.com/in/${profile.username}`,
    fullName: `${profile.firstName} ${profile.lastName}`,
    headline: profile.headline,
    currentTitle: currentRole?.title || null,
    currentCompany: currentRole?.companyName || null,
    location: profile.location?.locationShortName || null,
    connections: profile.network?.totalConnections || null,
    education: enrichment.educations?.data[0]?.schoolName || null,
    yearsOfExperience: calculateYearsOfExperience(enrichment.experiences?.data || []),
  };
}
```

---

## Common Enrichment Patterns

### Pattern 1: Enrich Inbound Leads

When a lead fills out a form with LinkedIn URL:

1. Fetch profile data immediately
2. Write to CRM before lead assignment
3. Use enriched data for routing (by seniority, industry, etc.)

### Pattern 2: Backfill Existing CRM

For existing contacts missing LinkedIn data:

1. Search by name + company (requires high-confidence matching)
2. Batch process in off-peak hours
3. Flag low-confidence matches for manual review

### Pattern 3: Monitor Job Changes

To detect when prospects change roles:

1. Store profile URN + last fetch timestamp
2. Re-fetch profiles periodically (weekly/monthly)
3. Compare `experiences[0]` to detect role changes
4. Trigger alerts for accounts where decision-makers changed companies

---

## Field Mapping Reference

### CRM → API Field Mapping

| CRM Use Case | API Path | Availability |
|--------------|----------|--------------|
| Contact name | `profile.firstName`, `profile.lastName` | Always |
| Job title | `enrichment.experiences[0].title` | Usually |
| Company | `enrichment.experiences[0].companyName` | Usually |
| Location (city) | `profile.location.locationShortName` | Often |
| Location (country) | `profile.location.countryCode` | Often |
| Profile URL | `linkedin.com/in/{profile.username}` | Always |
| Email | `profile.contactInfo.emailAddress` | Rarely (privacy) |
| Phone | `profile.contactInfo.phoneNumbers` | Rarely (privacy) |
| Seniority signal | `profile.network.totalConnections` | Usually |
| Career trajectory | `enrichment.experiences.data` (all) | Usually |
| Education | `enrichment.educations.data[0]` | Often |
| Skills | `enrichment.experiences[0].skills.data` | Sometimes |

---

## Accuracy & Privacy Considerations

### Data Freshness

- LinkedIn profiles are user-updated (not real-time)
- Job changes may lag by weeks/months
- Re-fetch profiles periodically for high-value contacts

### Privacy Limitations

- Most users hide email/phone (use InMail or other channels)
- Some users hide location or work history
- Premium LinkedIn members may have more restrictive privacy settings

### Matching Confidence

When searching by name:
- Common names return many results (manual review needed)
- Use company, location, or title filters to narrow matches
- Store match confidence score in CRM for audit

---

## Performance Tips

1. **Cache profiles** – don't fetch the same profile multiple times
2. **Batch searches** – if enriching a list, rate-limit your requests
3. **Prioritize high-value leads** – enrich hot leads immediately, backfill others later
4. **Use webhooks** (if available) – subscribe to job change events instead of polling

---

## Related Docs

- **[profile.md](../profile.md)** – basic profile fields
- **[profile-enrichment.md](../profile-enrichment.md)** – detailed work history and education
- **[search.md](../search.md)** – search by name, company, title, location
- **[company.md](../company.md)** – enrich company records alongside contacts
