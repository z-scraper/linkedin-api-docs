# Recruiting & Sourcing

Find candidates, evaluate experience, verify credentials, and track sourcing pipelines using LinkedIn data.

---

## Use Case Overview

Recruiting teams need to:

1. **Source candidates** – find professionals by title, skills, location, company
2. **Evaluate experience** – review work history, education, certifications
3. **Verify credentials** – confirm titles, employment dates, education
4. **Track pipeline** – monitor candidate activity, job changes, engagement

**Common scenarios:**
- Technical recruiters sourcing software engineers
- Executive search firms evaluating C-level candidates
- Talent teams building passive candidate pools
- Agencies verifying resumes for client placements

---

## Recommended Workflow

### Step 1: Source Candidates

**Search by role + location:**

```bash
GET /search/people?keywords=software+engineer&location=San+Francisco&currentCompanies=Acme
```

**Filters to use:**
- `keywords` – job title or skills (e.g., "software engineer", "React developer")
- `location` – geographic targeting (use `/search/metadata/location` to find values)
- `currentCompanies` – target competitors or specific companies
- `schoolFilters` – alumni from specific universities
- `industries` – filter by industry (use `/search/metadata/industry` for values)

**Response includes:**
- Profile URN, username, name
- Headline (usually current role)
- Location
- Avatar

See **[search.md](../search.md)** for all search parameters.

---

### Step 2: Review Candidate Profile

Once you have a candidate, get full profile details:

```bash
GET /profile?username=williamhgates
GET /profile/experiences?username=williamhgates
```

**Key fields for evaluation:**
- `headline` – current role summary
- `location` – relocation considerations
- `isPremium` – may indicate active job seeker (not guaranteed)
- `isOpenToWork` – explicitly open to opportunities
- `network.totalConnections` – rough seniority/network signal

See **[profile.md](../profile.md)** for core fields.

---

### Step 3: Evaluate Work History

The experiences endpoint provides detailed work history:

```bash
GET /profile/experiences?username=williamhgates
```

**Use work history to assess:**

| Assessment | Data Points | Notes |
|------------|-------------|-------|
| **Years of experience** | Sum `duration` across `experiences` | Parse "2 yrs 3 mos" format |
| **Career progression** | Title changes over time | Look for IC → lead → manager → director |
| **Company quality** | `companyName`, `companyUrn` | Lookup company size/industry |
| **Role stability** | Time at each role | Frequent short stints may be red flag |
| **Skills** | `experiences[].skills.data` | User-tagged, not verified |
| **Remote experience** | `experiences[].locationType` | "Remote", "Hybrid", "On-site" |

See **[profile.md](../profile.md)** for full schema.

---

### Step 4: Verify Education & Credentials

**Education verification:**

```json
{
  "educations": {
    "data": [
      {
        "schoolName": "Harvard University",
        "degree": "Bachelor's degree",
        "fieldOfStudy": "Computer Science",
        "startDate": { "year": 2010 },
        "endDate": { "year": 2014 }
      }
    ]
  }
}
```

**Certification verification:**

```json
{
  "licensesAndCertifications": {
    "data": [
      {
        "name": "AWS Certified Solutions Architect",
        "issuingOrganization": "Amazon Web Services",
        "issuedDate": { "year": 2023 },
        "expirationDate": { "year": 2026 },
        "credentialUrl": "https://www.credly.com/badges/..."
      }
    ]
  }
}
```

**What to verify:**
- Degree matches resume
- Graduation dates align with work history
- Certifications are current (check `expirationDate`)
- Credential URLs lead to valid issuer pages

---

## Example: Full Candidate Evaluation

```typescript
async function evaluateCandidate(username: string) {
  // Get profile + work history
  const [profile, experiences] = await Promise.all([
    getProfile({ username }),
    getProfileExperiences({ username }),
  ]);

  // Extract current role
  const currentRole = experiences.data?.find(exp => !exp.endDate);

  // Calculate years of experience
  const totalYears = calculateYearsOfExperience(experiences.data || []);

  return {
    // Contact info
    name: `${profile.firstName} ${profile.lastName}`,
    linkedInUrl: `https://linkedin.com/in/${profile.username}`,
    location: profile.location?.locationShortName,
    
    // Current status
    currentTitle: currentRole?.title,
    currentCompany: currentRole?.companyName,
    isOpenToWork: profile.isOpenToWork,
    
    // Experience assessment
    totalYearsExperience: totalYears,
    numberOfRoles: experiences.data?.length || 0,
    
    // Network signal
    connections: profile.network?.totalConnections,
  };
}
```

---

## Common Recruiting Patterns

### Pattern 1: Boolean Search

Use advanced search with multiple filters:

```bash
GET /search/people?keywords=software+engineer+python+aws&location=San+Francisco&experienceLevels=mid-senior-level
```

Combine with profile evaluation to build sourcing lists.

### Pattern 2: Competitor Sourcing

Target employees at competitor companies:

```bash
GET /search/people?keywords=engineer&currentCompanies=Acme
```

Then reach out via LinkedIn InMail or email (if available).

### Pattern 3: Alumni Sourcing

Target alumni from specific schools:

```bash
GET /search/people?keywords=software+engineer&schoolFilters=Stanford
```

Useful for campus recruiting or alumni network outreach.

### Pattern 4: Passive Candidate Monitoring

Track high-value candidates for job changes:

1. Store profile URN + username in ATS
2. Re-fetch profiles monthly
3. Detect job changes (compare `experiences[0]`)
4. Trigger outreach when candidate changes roles or companies

### Pattern 5: Resume Verification

When a candidate submits a resume:

1. Extract LinkedIn URL from resume
2. Fetch profile + enrichment data
3. Compare submitted work history to LinkedIn data
4. Flag discrepancies (title mismatches, date gaps, missing roles)

---

## Sourcing Tips

### Search Strategy

1. **Start broad, then filter** – begin with title/skill keywords, narrow by location/company
2. **Use location hierarchy** – search by metro area, not specific city
3. **Combine current + past companies** – cast wider net with `passCompanies[]` filter
4. **Try variations** – "software engineer" vs "SWE" vs "backend engineer"

### Candidate Prioritization

**High-priority signals:**
- `isOpenToWork` badge
- Recent job change (within 6 months)
- Premium membership (may indicate job search)
- Low connection count at new company (settling in)

**Low-priority signals:**
- Long tenure at current company (>3 years)
- Recent promotion
- High connection count at current company (established)

### Data Quality Checks

Before reaching out, verify:
- Profile is complete (not just name + headline)
- Work history is recent (profile not abandoned)
- Location matches your requirements
- Current role matches search intent

---

## Field Mapping Reference

### ATS → API Field Mapping

| ATS Field | API Path | Availability |
|-----------|----------|--------------|
| Candidate name | `profile.firstName`, `profile.lastName` | Always |
| LinkedIn URL | `linkedin.com/in/{profile.username}` | Always |
| Current title | `experiences.data[0].title` | Usually |
| Current company | `experiences.data[0].companyName` | Usually |
| Location | `profile.location.locationShortName` | Often |
| Years of experience | Calculate from `experiences.data` | Usually |
| Education | `educations.data[0]` (via `/profile/educations`) | Often |
| Degree | `educations.data[0].degree` (via `/profile/educations`) | Often |
| Certifications | `licenses.data` (via `/profile/licenses`) | Sometimes |
| Skills | Aggregate from `experiences[].skills.data` | Sometimes |
| Open to work | `profile.isOpenToWork` | Always (but often false) |
| Email | `contact.emailAddress` (via `/profile/contact`) | Rarely |
| Phone | `contact.phoneNumbers` (via `/profile/contact`) | Rarely |

---

## Accuracy Considerations

### Data Freshness

- LinkedIn profiles are user-updated (may lag reality by weeks/months)
- Job changes may not be reflected immediately
- Some users rarely update their profiles

**Mitigation:**
- Cross-reference with other sources (company websites, press releases)
- Ask candidates to confirm details during outreach

### Privacy Limitations

- Most users hide contact info (email/phone)
- Some hide location or work history
- Premium users may have restricted profiles

**Mitigation:**
- Use LinkedIn InMail for outreach
- Build multi-channel sourcing (email from other sources)

### Verification Limits

- Skills are self-reported (not verified by LinkedIn)
- Employment dates may be approximate (month/year only)
- Some users embellish titles

**Mitigation:**
- Verify credentials during interview process
- Check references for critical hires
- Use credential URLs for certifications

---

## Compliance & Ethics

### Legal Considerations

- **Terms of Service** – ensure your use complies with LinkedIn's ToS and your API provider's terms
- **Data protection** – handle candidate data per GDPR, CCPA, and local privacy laws
- **Equal opportunity** – do not use LinkedIn data to discriminate (age, gender, etc.)

### Ethical Sourcing

- **Respect privacy** – do not mass-email candidates without consent
- **Be transparent** – identify yourself and your company in outreach
- **Honor opt-outs** – respect "not interested" responses

---

## Performance Tips

1. **Cache search results** – don't re-run identical searches
2. **Paginate efficiently** – fetch 20-50 results per page, not 1000 at once
3. **Rate limit outreach** – avoid spamming candidates with rapid-fire messages
4. **Batch profile fetches** – if evaluating a list, space out requests

---

## Related Docs

- **[search.md](../search.md)** – people search filters and parameters
- **[profile.md](../profile.md)** – basic profile fields + work history
- **[search-metadata.md](../search-metadata.md)** – location and industry filter values
