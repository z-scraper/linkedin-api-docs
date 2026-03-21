# Market Research

Analyze hiring trends, company growth patterns, industry shifts, and competitive landscapes using LinkedIn data.

---

## Use Case Overview

Market researchers, analysts, and strategists need to:

1. **Track hiring trends** – identify growing companies, hot roles, emerging skills
2. **Analyze company growth** – measure headcount changes, geographic expansion, team composition
3. **Monitor competitive landscape** – track competitor hiring, executive changes, product launches
4. **Identify market opportunities** – spot underserved segments, talent gaps, emerging industries

**Common scenarios:**
- Investors evaluating portfolio companies or deal targets
- Consulting firms analyzing industry trends for clients
- Product teams identifying market gaps
- Recruiting firms forecasting talent demand

---

## Recommended Workflows

### Workflow 1: Hiring Trend Analysis

**Goal:** Understand which roles/skills are in demand in a specific industry or geography.

**Steps:**

1. **Search for job postings:**

```bash
GET /api/search/jobs?keywords=data+scientist&industries[]=96&datePosted=PAST_MONTH
```

2. **Analyze job attributes:**
   - Most common titles
   - Required skills (from job descriptions)
   - Geographic distribution
   - Company types hiring (startups vs enterprises)

3. **Track over time:**
   - Run monthly snapshots
   - Compare job volume month-over-month
   - Identify seasonal patterns

See **[job.md](../job.md)** for job posting fields.

---

### Workflow 2: Company Growth Tracking

**Goal:** Measure how fast a company is growing by tracking employee counts.

**Steps:**

1. **Get baseline company data:**

```bash
GET /api/company?name=Stripe
```

**Key metric:** `employeesOnLinkedIn`

2. **Track over time:**
   - Fetch company profile monthly
   - Record `employeesOnLinkedIn` in a time series
   - Calculate growth rate

3. **Analyze by department:**

```bash
GET /api/search/people?keywords=engineer&currentCompanies[]=35562
GET /api/search/people?keywords=sales&currentCompanies[]=35562
```

Count results to estimate department sizes.

See **[company.md](../company.md)** for company fields.

---

### Workflow 3: Competitive Intelligence

**Goal:** Track competitor activity, executive changes, and strategic shifts.

**Steps:**

1. **Monitor executive team:**

```bash
GET /api/search/people?keywords=CTO&currentCompanies[]=<competitor-id>
```

Track:
- New executive hires (signal of strategic shift)
- Executive departures (churn signal)
- Title changes (promotions = growth)

2. **Analyze hiring focus:**

```bash
GET /api/search/jobs?companies[]=<competitor-id>&datePosted=PAST_MONTH
```

High-volume hiring in specific roles indicates:
- Product expansion (e.g., hiring data engineers → building data products)
- Market entry (e.g., hiring sales in new region)
- Technology shifts (e.g., hiring ML engineers → AI focus)

3. **Track employee sentiment (proxy):**
   - Growth in employee count = positive signal
   - Declining count = potential churn/layoffs
   - High turnover in leadership = instability

---

### Workflow 4: Talent Pool Analysis

**Goal:** Understand talent availability in a specific location or skill set.

**Steps:**

1. **Search for professionals:**

```bash
GET /api/search/people?keywords=React+developer&location[]=103644278
```

2. **Analyze supply:**
   - Total result count
   - Experience level distribution (junior vs senior)
   - Current employment status (`isOpenToWork`)

3. **Identify talent sources:**
   - Which companies have the most engineers? (group by `currentCompanies`)
   - Which schools produce the most graduates? (group by `schoolFilters`)

---

## Example: Comprehensive Market Analysis

```typescript
async function analyzeMarket(params: {
  industry: string;
  role: string;
  location: string;
}) {
  // 1. Job demand analysis
  const jobs = await searchJobs({
    keywords: params.role,
    industries: [params.industry],
    locations: [params.location],
    datePosted: 'PAST_MONTH',
    limit: 50,
  });

  const jobsByCompany = groupBy(jobs, 'companyName');
  const topHiringCompanies = Object.entries(jobsByCompany)
    .sort((a, b) => b[1].length - a[1].length)
    .slice(0, 10);

  // 2. Talent supply analysis
  const professionals = await searchPeople({
    keywords: params.role,
    location: [params.location],
    limit: 100,
  });

  const openToWork = professionals.filter(p => p.isOpenToWork).length;
  const supplyDemandRatio = openToWork / jobs.length;

  // 3. Salary signal analysis (from job postings)
  const salaryData = jobs
    .filter(j => j.salary) // Not always available
    .map(j => parseSalary(j.salary));

  return {
    demand: {
      totalJobs: jobs.length,
      topHiringCompanies: topHiringCompanies.map(([name, jobs]) => ({
        company: name,
        jobCount: jobs.length,
      })),
    },
    supply: {
      totalProfessionals: professionals.length,
      openToWork,
      supplyDemandRatio,
    },
    compensation: {
      medianSalary: median(salaryData),
      salaryRange: { min: min(salaryData), max: max(salaryData) },
    },
  };
}
```

---

## Common Research Patterns

### Pattern 1: Time-Series Tracking

Track metrics over time to identify trends:

**Metrics to track:**
- Company headcount (`employeesOnLinkedIn`)
- Job posting volume (by title, company, location)
- Talent supply (people with specific skills in a location)
- Executive changes (C-suite turnover)

**Cadence:**
- Weekly for fast-moving markets (e.g., AI hiring)
- Monthly for most use cases
- Quarterly for long-term trend analysis

### Pattern 2: Comparative Analysis

Compare metrics across companies, regions, or time periods:

**Examples:**
- **Company vs company:** Stripe vs Square hiring rates
- **Region vs region:** SF vs Austin for data scientists
- **Time period:** Q1 2024 vs Q1 2025 hiring volume

### Pattern 3: Cohort Analysis

Track groups of companies or professionals over time:

**Examples:**
- **Company cohort:** Track Series A startups from 2023 → measure growth
- **Professional cohort:** Track bootcamp grads from 2024 → measure career progression

### Pattern 4: Network Analysis

Map relationships between companies, people, and skills:

**Examples:**
- **Talent pipelines:** Which companies feed talent to which others?
- **Skill clusters:** Which skills appear together in profiles?
- **Alumni networks:** Where do graduates from specific schools work?

---

## Data Collection Strategies

### Sampling vs Exhaustive Search

**Sampling (faster, cheaper):**
- Fetch 50-100 results per query
- Use for directional insights
- Good for trend detection

**Exhaustive (slower, more accurate):**
- Paginate through all results (up to 1000 per query)
- Use for precise counts
- Good for competitive benchmarking

### Filtering for Relevance

Use search filters to narrow focus:

| Research Question | Filters to Use |
|-------------------|----------------|
| "What skills are hot in SF?" | `location`, `keywords` (iterate over skill terms) |
| "Which companies are hiring most?" | `companies[]` (compare job counts) |
| "How fast is Stripe growing?" | `currentCompanies[]`, track over time |
| "Where do MIT grads work?" | `schoolFilters[]`, group by `currentCompanies` |

---

## Metrics & KPIs

### Company Health Metrics

| Metric | Calculation | Interpretation |
|--------|-------------|----------------|
| **Headcount growth rate** | `(current - previous) / previous` | >20% = hypergrowth, <0% = contraction |
| **Hiring velocity** | Job postings per month | Indicates expansion plans |
| **Employee churn (proxy)** | Decrease in headcount | May indicate layoffs or attrition |
| **Executive stability** | C-suite tenure | High turnover = instability |

### Talent Market Metrics

| Metric | Calculation | Interpretation |
|--------|-------------|----------------|
| **Supply/demand ratio** | Professionals / job postings | <1 = tight market, >1 = surplus |
| **Open-to-work rate** | % of professionals with badge | High = easier hiring |
| **Median experience** | Median years of experience | Indicates seniority of talent pool |
| **Skill penetration** | % of profiles with skill X | Indicates skill adoption |

### Competitive Metrics

| Metric | Calculation | Interpretation |
|--------|-------------|----------------|
| **Relative growth** | Company A growth / Company B growth | Who's winning the talent race? |
| **Hiring focus** | Top 3 roles by job volume | What's the strategic priority? |
| **Geographic expansion** | New locations in job postings | Market entry signals |
| **Executive poaching** | Competitor → your company hires | Talent magnet or desperate? |

---

## Accuracy Considerations

### Data Lag

- Job postings may be outdated (filled but not removed)
- Profiles may not reflect recent job changes
- Company data may lag by days/weeks

**Mitigation:**
- Use `datePosted` filter for fresh job data
- Track trends over time (averages out noise)
- Cross-reference with other data sources

### Sampling Bias

- LinkedIn penetration varies by region (high in US, lower in Asia)
- Some industries are underrepresented (blue-collar, retail)
- Premium users may be overrepresented in results

**Mitigation:**
- Acknowledge limitations in analysis
- Use comparative metrics (ratio, not absolutes)
- Combine with other data sources (government labor stats, etc.)

### Privacy & Completeness

- Some users hide employment history
- Contact info is usually private
- Profile completeness varies widely

**Mitigation:**
- Use large sample sizes to average out gaps
- Focus on directional trends, not precise counts

---

## Compliance & Ethics

### Legal Considerations

- **Data usage** – comply with privacy laws (GDPR, CCPA)
- **Terms of service** – respect LinkedIn's ToS and API provider terms
- **Competitive intelligence** – ensure research is legal and ethical

### Ethical Research Practices

- **Transparency** – disclose data sources in reports
- **Privacy** – don't identify individuals in public reports
- **Accuracy** – acknowledge limitations and biases
- **Intent** – use insights responsibly (not for harassment or discrimination)

---

## Performance Tips

1. **Cache aggressively** – company/profile data changes slowly
2. **Use pagination wisely** – fetch only what you need for analysis
3. **Schedule batch jobs** – run time-series tracking off-peak
4. **Store historical data** – build your own time-series database

---

## Example Use Cases

### Use Case 1: Investment Due Diligence

Investor evaluating a Series B SaaS company:

1. Track headcount growth (monthly for 12 months)
2. Analyze hiring focus (engineering vs sales ratio)
3. Identify executive changes (CRO, CFO hires = scaling signal)
4. Compare to competitors (relative growth rate)

### Use Case 2: Talent Market Report

Recruiting firm publishing "State of Data Science 2025":

1. Job posting volume by location (SF, NYC, Austin, Seattle)
2. Salary ranges by experience level
3. Most in-demand skills (from job descriptions)
4. Supply/demand ratio by region

### Use Case 3: Competitive Product Strategy

Product team deciding where to expand:

1. Track competitor hiring in specific roles (e.g., mobile engineers)
2. Identify new product bets (AI engineers = AI product launch)
3. Monitor executive changes (new CPO = product refresh)
4. Analyze job descriptions for feature clues

---

## Related Docs

- **[search.md](../search.md)** – search people, companies, jobs
- **[company.md](../company.md)** – company profile fields
- **[job.md](../job.md)** – job posting fields
- **[profile-enrichment.md](../profile-enrichment.md)** – detailed work history
- **[search-metadata.md](../search-metadata.md)** – location and industry filters
