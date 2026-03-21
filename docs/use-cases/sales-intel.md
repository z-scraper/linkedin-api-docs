# Sales Intelligence

Research accounts, map organizational structure, identify decision-makers, and track buying signals using LinkedIn data.

---

## Use Case Overview

Sales teams need to:

1. **Research accounts** – understand company size, industry, growth, and structure
2. **Map org charts** – identify decision-makers, influencers, and champions
3. **Enrich CRM records** – add professional context to contacts
4. **Track buying signals** – detect job changes, hiring activity, funding events

**Common scenarios:**
- Account executives researching target accounts before outreach
- Sales development reps (SDRs) building multi-threaded account maps
- Customer success teams monitoring champion job changes
- RevOps teams enriching CRM data for segmentation

---

## Recommended Workflow

### Step 1: Research the Company

Start with the company profile:

```bash
GET /api/company?name=Microsoft
```

or

```bash
GET /api/search/companies?keywords=Microsoft
```

**Key fields for account research:**

| Field | Use Case |
|-------|----------|
| `employeesOnLinkedIn` | Company size signal |
| `industry` | Vertical targeting |
| `specialties` | Product/service focus |
| `locations` | Geographic footprint |
| `description` | Company positioning |
| `followerCount` | Brand reach |
| `website` | Company domain |

See **[company.md](../company.md)** for full schema.

---

### Step 2: Identify Decision-Makers

Search for employees by role:

```bash
GET /api/search/people?keywords=VP+Sales&currentCompanies[]=1035
```

**Target personas by title keywords:**

| Persona | Keywords | Notes |
|---------|----------|-------|
| C-suite | `CEO`, `CTO`, `CFO`, `COO` | Ultimate decision authority |
| VP-level | `VP`, `Vice President`, `Head of` | Budget owners |
| Directors | `Director`, `Senior Director` | Influencers |
| Managers | `Manager`, `Lead`, `Senior Manager` | End users |

**Filter by department:**
- Engineering: `engineer`, `developer`, `architect`
- Sales: `sales`, `revenue`, `business development`
- Marketing: `marketing`, `demand gen`, `content`
- Operations: `operations`, `ops`, `chief of staff`

See **[search.md](../search.md)** for search parameters.

---

### Step 3: Build Account Map

For each decision-maker, get full profile:

```bash
GET /api/profile?username=williamhgates
GET /api/profile/enrichment?username=williamhgates
```

**Extract for account map:**

```typescript
{
  name: `${profile.firstName} ${profile.lastName}`,
  title: enrichment.experiences[0].title,
  department: inferDepartment(enrichment.experiences[0].title),
  tenure: enrichment.experiences[0].duration,
  linkedInUrl: `linkedin.com/in/${profile.username}`,
  location: profile.location.locationShortName,
  connections: profile.network.totalConnections, // Seniority signal
}
```

**Map organizational structure:**
- Group contacts by department
- Identify reporting lines (if visible)
- Note who's connected to whom (use `/profile/relationships` if available)

---

### Step 4: Prioritize Contacts

**Prioritization signals:**

| Signal | Interpretation | API Field |
|--------|----------------|-----------|
| **High connection count** | Senior, influential | `network.totalConnections` |
| **Recent job change** | Onboarding, budget available | `experiences[0].startDate` |
| **Long tenure** | Established, harder to reach | `experiences[0].duration` |
| **Premium member** | Active LinkedIn user | `isPremium` |
| **Creator mode** | Engages with content | `isCreator` |
| **"Hiring" badge** | Team growth = budget | `isHiring` |

**Outreach order:**
1. Champions (existing relationships)
2. Recently promoted decision-makers
3. New hires in target roles
4. Established executives (hardest to reach)

---

## Example: Full Account Research

```typescript
async function researchAccount(companyName: string) {
  // Step 1: Get company profile
  const companies = await searchCompanies({ keywords: companyName, limit: 1 });
  const company = companies[0];
  const companyDetails = await getCompany({ id: company.id });

  // Step 2: Find decision-makers
  const titles = ['CEO', 'CTO', 'VP Engineering', 'Director of Sales'];
  const decisionMakers = [];

  for (const title of titles) {
    const people = await searchPeople({
      keywords: title,
      currentCompanies: [company.id],
      limit: 5,
    });
    
    // Get full profiles
    for (const person of people) {
      const [profile, enrichment] = await Promise.all([
        getProfile({ username: person.username }),
        getProfileEnrichment({ username: person.username }),
      ]);
      
      const currentRole = enrichment.experiences?.data.find(exp => !exp.endDate);
      
      decisionMakers.push({
        name: person.fullName,
        title: currentRole?.title || profile.headline,
        tenure: currentRole?.duration,
        location: profile.location?.locationShortName,
        connections: profile.network?.totalConnections,
        linkedInUrl: `https://linkedin.com/in/${profile.username}`,
        isHiring: profile.isHiring,
        recentlyJoined: isRecent(currentRole?.startDate),
      });
    }
  }

  return {
    company: {
      name: companyDetails.name,
      size: companyDetails.employeesOnLinkedIn,
      industry: companyDetails.industry,
      website: companyDetails.website,
      followerCount: companyDetails.followerCount,
    },
    decisionMakers: decisionMakers.sort((a, b) => b.connections - a.connections),
  };
}
```

---

## Common Sales Intelligence Patterns

### Pattern 1: Multi-Threaded Account Penetration

Don't rely on a single contact. Map 3-5 personas:

1. **Economic buyer** – VP/C-level with budget authority
2. **Technical buyer** – Director/architect who evaluates product
3. **Champion** – power user who advocates internally
4. **Influencer** – respected team member who sways decisions
5. **End user** – individual contributor who will use product

### Pattern 2: Job Change Alerts

Monitor champion accounts for job changes:

1. Store profile URN + company in CRM
2. Re-fetch profiles monthly
3. Detect company changes (`experiences[0].companyName`)
4. Trigger outreach to champions at new companies

### Pattern 3: Hiring Activity as Buying Signal

Companies hiring for specific roles may need supporting tools:

```bash
GET /api/search/jobs?companies[]=1035&keywords=data+engineer
```

If a company is hiring data engineers → they may need data infrastructure tools.

### Pattern 4: Executive Network Analysis

Identify warm introductions:

1. Get your contact's connections (if API supports `/profile/relationships`)
2. Cross-reference with target account decision-makers
3. Ask for introductions to shared connections

### Pattern 5: Competitive Intelligence

Track competitor sales team growth:

```bash
GET /api/search/people?keywords=account+executive&currentCompanies[]=<competitor-id>
```

Growing sales team = competitor scaling = competitive threat.

---

## Enrichment for CRM

### Recommended CRM Fields

| CRM Field | API Source | Update Frequency |
|-----------|------------|------------------|
| LinkedIn URL | `profile.username` | Once (immutable) |
| Full name | `profile.firstName`, `profile.lastName` | Monthly |
| Title | `enrichment.experiences[0].title` | Monthly |
| Company | `enrichment.experiences[0].companyName` | Monthly |
| Department | Infer from title | Monthly |
| Location | `profile.location.locationShortName` | Quarterly |
| Tenure | `enrichment.experiences[0].duration` | Monthly |
| Seniority | `network.totalConnections` | Quarterly |
| Hiring badge | `profile.isHiring` | Weekly |
| Job change flag | Compare current company | Monthly |

### Enrichment Automation

**Trigger enrichment on:**
- New lead creation
- Contact import
- Opportunity stage change
- Account assignment to rep

**Batch enrichment for:**
- Existing CRM backfill
- Quarterly data refresh
- Campaign target list prep

---

## Buying Signal Detection

### Signals to Track

| Signal | Interpretation | Data Source |
|--------|----------------|-------------|
| **Job change (inbound)** | New decision-maker, open to change | Profile enrichment |
| **Job change (outbound)** | Champion moved, follow to new company | Profile enrichment |
| **Hiring activity** | Team growth = budget available | Job search |
| **Recent funding** | Capital to spend | Company profile |
| **New office** | Geographic expansion | Company locations |
| **Executive hire** | Strategic shift, new initiatives | People search + enrichment |
| **Content engagement** | Brand awareness, research phase | Profile activity (if available) |

### Operationalizing Signals

1. **Monitor weekly** – re-fetch profiles for high-value accounts
2. **Score signals** – weight by relevance to your product
3. **Route leads** – assign hot accounts to senior reps
4. **Automate outreach** – trigger emails for job change signals

---

## Field Mapping Reference

### CRM Account Object

| Salesforce/HubSpot Field | API Source |
|--------------------------|------------|
| Account Name | `company.name` |
| Company Size | `company.employeesOnLinkedIn` |
| Industry | `company.industry` |
| Website | `company.website` |
| LinkedIn URL | `company.universalName` |
| Follower Count | `company.followerCount` |
| Headquarters | `company.locations[0]` |

### CRM Contact Object

| Salesforce/HubSpot Field | API Source |
|--------------------------|------------|
| Full Name | `profile.firstName + profile.lastName` |
| Title | `enrichment.experiences[0].title` |
| Company | `enrichment.experiences[0].companyName` |
| LinkedIn URL | `linkedin.com/in/{profile.username}` |
| Location | `profile.location.locationShortName` |
| Years of Experience | Calculate from `experiences` |
| Seniority | `network.totalConnections` |

---

## Accuracy Considerations

### Data Freshness

- Job changes may lag reality by weeks
- Titles may be outdated or self-styled
- Some users rarely update profiles

**Mitigation:**
- Cross-check with company website
- Verify during discovery calls
- Re-enrich before major outreach

### Privacy Limitations

- Contact info (email/phone) usually hidden
- Some decision-makers have private profiles
- Org chart visibility varies by company

**Mitigation:**
- Use multi-channel outreach (LinkedIn + email tools)
- Build relationships with accessible contacts first
- Use company search to estimate team sizes

---

## Compliance & Ethics

### Legal Considerations

- **Data usage** – comply with GDPR, CCPA, and local privacy laws
- **Terms of service** – respect LinkedIn's ToS and API provider terms
- **CAN-SPAM** – follow email marketing laws for automated outreach

### Ethical Sales Practices

- **Transparency** – identify yourself and company in outreach
- **Relevance** – only contact decision-makers with relevant offers
- **Respect boundaries** – honor opt-outs and "not interested" signals
- **Data minimization** – don't scrape/store data you don't need

---

## Performance Tips

1. **Cache company data** – companies change less frequently than profiles
2. **Batch contact enrichment** – enrich 10-20 contacts per account, not 100+
3. **Prioritize accounts** – focus on high-value accounts first
4. **Automate monitoring** – use scheduled jobs for job change detection

---

## Related Docs

- **[company.md](../company.md)** – company profile fields
- **[search.md](../search.md)** – people and company search
- **[profile.md](../profile.md)** – profile basics
- **[profile-enrichment.md](../profile-enrichment.md)** – work history and org context
- **[job.md](../job.md)** – job postings for hiring signal detection
