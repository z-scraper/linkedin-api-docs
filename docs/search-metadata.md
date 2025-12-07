# Search Metadata API Documentation

Get valid filter values for search endpoints (locations, industries, job functions, service categories, and product categories).

> ⚠️ **Note**: Metadata endpoints provide autocomplete/typeahead functionality for search filters. Use these to get valid IDs before calling main search endpoints.

---

## Metadata Endpoints Overview

| Endpoint                            | Description                   | Used In Search Endpoints          |
| ----------------------------------- | ----------------------------- | --------------------------------- |
| `/search/metadata/location`         | Search for locations          | People, Jobs, Services, Companies |
| `/search/metadata/industry`         | Search for industries         | People, Jobs, Companies, Posts    |
| `/search/metadata/job-function`     | Search for job functions      | Jobs                              |
| `/search/metadata/service-category` | Search for service categories | People, Services                  |
| `/search/metadata/product-category` | Search for product categories | Products                          |

---

## Common Query Parameters

All metadata endpoints use the same query parameter:

| Field    | Type   | Required | Description               | Example     |
| -------- | ------ | -------- | ------------------------- | ----------- |
| `search` | string | **Yes**  | Search query (min 1 char) | `"Seattle"` |

---

## Response Schemas

### 1. Location Metadata

**Endpoint**: `GET /api/search/metadata/location?search={query}`

**Response Schema**:

```typescript
{
  id: string; // Location ID for search filters
  trackingUrn: string; // Tracking URN
  entityUrn: string; // Entity URN
  name: string; // Location name (human-readable)
  countryCode?: string; // ISO country code (e.g., "US", "GB")
}
```

**Example**:

```json
{
  "id": "103644278",
  "trackingUrn": "urn:li:geo:103644278",
  "entityUrn": "urn:li:fsd_geo:103644278",
  "name": "Seattle, Washington, United States",
  "countryCode": "US"
}
```

---

### 2. Industry Metadata

**Endpoint**: `GET /api/search/metadata/industry?search={query}`

**Response Schema**:

```typescript
{
  id: string; // Industry ID for search filters
  trackingUrn: string; // Tracking URN
  entityUrn: string; // Entity URN
  name: string; // Industry name
}
```

**Example**:

```json
{
  "id": "96",
  "trackingUrn": "urn:li:industry:96",
  "entityUrn": "urn:li:fsd_industry:96",
  "name": "Information Technology & Services"
}
```

**Common Industries**:

- **96**: Information Technology & Services
- **4**: Computer Software
- **6**: Internet
- **14**: Financial Services
- **43**: Computer & Network Security
- **137**: Telecommunications

---

### 3. Job Function Metadata

**Endpoint**: `GET /api/search/metadata/job-function?search={query}`

**Response Schema**:

```typescript
{
  id: string; // Job function ID for search filters
  trackingUrn: string; // Tracking URN
  entityUrn: string; // Entity URN
  name: string; // Job function name
}
```

**Example**:

```json
{
  "id": "eng",
  "trackingUrn": "urn:li:jobFunction:eng",
  "entityUrn": "urn:li:fsd_jobFunction:eng",
  "name": "Engineering"
}
```

**Common Job Functions**:

- **eng**: Engineering
- **it**: Information Technology
- **des**: Design
- **mkt**: Marketing
- **sal**: Sales
- **fin**: Finance
- **hum**: Human Resources
- **opr**: Operations
- **bus**: Business Development
- **con**: Consulting
- **edu**: Education
- **pm**: Project Management
- **pur**: Purchasing
- **qa**: Quality Assurance
- **res**: Research
- **scie**: Science
- **supp**: Support
- **wrt**: Writing/Editing

---

### 4. Service Category Metadata

**Endpoint**: `GET /api/search/metadata/service-category?search={query}`

**Response Schema**:

```typescript
{
  id: string; // Service category ID for search filters
  trackingUrn: string; // Tracking URN
  entityUrn: string; // Entity URN
  name: string; // Service category name
}
```

**Example**:

```json
{
  "id": "826",
  "trackingUrn": "urn:li:serviceCategory:826",
  "entityUrn": "urn:li:fsd_serviceCategory:826",
  "name": "Web Development"
}
```

**Common Service Categories**:

- **826**: Web Development
- **71**: Graphic Design
- **15**: Content Writing
- **12**: Digital Marketing
- **45**: Video Editing
- **23**: Data Entry
- **89**: Logo Design
- **34**: SEO
- **56**: Mobile App Development
- **78**: Social Media Marketing

---

### 5. Product Category Metadata

**Endpoint**: `GET /api/search/metadata/product-category?search={query}`

**Response Schema**:

```typescript
{
  id: string; // Product category ID for search filters
  trackingUrn: string; // Tracking URN
  entityUrn: string; // Entity URN
  name: string; // Product category name
  logo: Image[]; // Category logo (optional)
}
```

**Example**:

```json
{
  "id": "668243",
  "trackingUrn": "urn:li:standardizedProduct:668243",
  "entityUrn": "urn:li:fsd_organizationProduct:668243",
  "name": "Atlassian",
  "logo": [
    {
      "height": 200,
      "width": 200,
      "url": "https://media.licdn.com/dms/image/...",
      "expiredAt": "2025-12-25T00:00:00.000Z"
    }
  ]
}
```

---

## Field Descriptions

### Common Fields

- **id**: Unique identifier to use in search filter parameters
- **trackingUrn**: Internal tracking URN (for analytics)
- **entityUrn**: Entity URN (for API operations)
- **name**: Human-readable name to display in UI

### Location-Specific Fields

- **countryCode**: ISO 3166-1 alpha-2 country code
- **name**: Full location string (city, state/province, country)

### Product-Specific Fields

- **logo**: Optional company/product logo (multiple resolutions)

---

## Usage Workflow

### Step 1: Get Metadata

```typescript
// Get location IDs
GET /api/search/metadata/location?search=Seattle

// Response
[
  {
    "id": "103644278",
    "name": "Seattle, Washington, United States",
    "countryCode": "US"
  },
  {
    "id": "103035651",
    "name": "Greater Seattle Area",
    "countryCode": "US"
  }
]
```

### Step 2: Use IDs in Search

```typescript
// Use location ID in people search
GET /api/search/people?keywords=engineer&location[]=103644278
```

---

## Best Practices

1. **Autocomplete UI**: Use metadata endpoints for typeahead/autocomplete dropdowns:

   ```typescript
   // User types "seat..."
   const locations = await fetch('/api/search/metadata/location?search=seat');
   // Show: Seattle, Seatac, Seat Pleasant, etc.
   ```

2. **Cache frequently used values**:

   ```typescript
   // Common industries rarely change
   const IT_INDUSTRY_ID = '96';
   const SOFTWARE_INDUSTRY_ID = '4';
   ```

3. **Validate user input**:

   ```typescript
   // Before searching, validate location exists
   const locations = await getMetadata('location', userInput);
   if (locations.length === 0) {
     return 'Location not found';
   }
   ```

4. **Display name, submit ID**:

   ```html
   <select>
     <option value="103644278">Seattle, Washington, United States</option>
     <option value="103035651">Greater Seattle Area</option>
   </select>
   ```

5. **Multi-select filters**:

   ```typescript
   // Allow users to select multiple industries
   const selectedIndustries = ['96', '4', '6']; // IT, Software, Internet
   GET /api/search/people?industries[]=96&industries[]=4&industries[]=6
   ```

6. **Fuzzy matching** - Metadata endpoints handle typos and partial matches

7. **Case insensitive** - Searches work regardless of capitalization

---

## Common Use Cases

### Location Autocomplete

```typescript
// User types: "san f"
GET /api/search/metadata/location?search=san%20f

// Returns:
// - San Francisco Bay Area
// - San Fernando, California
// - San Felipe, Mexico
// etc.
```

### Industry Filter Dropdown

```typescript
// Build industry filter
GET /api/search/metadata/industry?search=tech

// Returns:
// - Information Technology & Services (96)
// - Computer Software (4)
// - Computer & Network Security (43)
// - Biotechnology Research (26)
```

### Job Function Selection

```typescript
// Get all engineering-related functions
GET /api/search/metadata/job-function?search=eng

// Returns:
// - Engineering (eng)
// - Software Engineering (se)
// - Engineering Management (em)
```

### Service Category Filtering

```typescript
// Find design services
GET /api/search/metadata/service-category?search=design

// Returns:
// - Graphic Design (71)
// - UI/UX Design (102)
// - Logo Design (89)
// - Web Design (45)
```

### Product Search Setup

```typescript
// Search for CRM products
GET /api/search/metadata/product-category?search=CRM

// Returns product categories matching "CRM"
// Then use IDs in /search/products
```

---

## Error Handling

```typescript
// No results found
GET /api/search/metadata/location?search=xyz123invalid

// Response: []

// Handle gracefully
if (results.length === 0) {
  showMessage('No locations found. Try a different search term.');
}
```

---

## Performance Tips

1. **Debounce autocomplete requests** (300-500ms):

   ```typescript
   const debouncedSearch = debounce(async (query) => {
     const results = await fetchMetadata(query);
     updateUI(results);
   }, 300);
   ```

2. **Minimum query length** - Wait for 2-3 characters before searching

3. **Limit results displayed** - Show top 10-20 results in dropdown

4. **Cache popular searches** - Store common locations/industries client-side

5. **Parallel requests** - Fetch multiple metadata types simultaneously if needed

---

## Integration Example

```typescript
// Complete workflow: metadata → search
async function searchPeopleByLocation(keyword: string, locationQuery: string) {
  // Step 1: Get location ID
  const locations = await fetch(`/api/search/metadata/location?search=${locationQuery}`).then((r) =>
    r.json()
  );

  if (locations.length === 0) {
    throw new Error('Location not found');
  }

  // Step 2: Use location ID in people search
  const locationId = locations[0].id;
  const people = await fetch(
    `/api/search/people?keywords=${keyword}&location[]=${locationId}`
  ).then((r) => r.json());

  return people;
}

// Usage
const results = await searchPeopleByLocation('engineer', 'Seattle');
```

---

## Notes

- **Real-time updates**: Metadata reflects current LinkedIn data
- **Localization**: Location names are in English; LinkedIn may localize in future
- **Completeness**: Not all entities have metadata endpoints (e.g., skills, schools require different endpoints)
- **Rate limits**: Metadata endpoints are lightweight; suitable for autocomplete
- **Ordering**: Results are sorted by relevance to search query
- **No pagination**: Metadata endpoints return all matching results (typically <100)
