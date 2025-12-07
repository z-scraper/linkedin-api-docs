# Ad Library API Documentation

Search and retrieve LinkedIn advertising data including sponsored posts, employer branding ads, and carousel advertisements.

> ⚠️ **Note**: Many fields are optional and depend on ad type, data availability, and LinkedIn's ad library visibility settings. Only fields listed as **Core** should be treated as always present.

---

## Query Parameters

### Ad Library Search

| Field             | Type     | Required | Description                          | Example                        |
| ----------------- | -------- | -------- | ------------------------------------ | ------------------------------ |
| `keywords`        | string   | **Yes**  | Search query for ads                 | `"marketing"`                  |
| `account`         | string   | No       | Filter by advertiser account name    | `"microsoft"`                  |
| `country`         | string[] | No       | Array of country codes to filter ads | `["ALBANIA", "UNITED_STATES"]` |
| `dateOption`      | enum     | No       | Predefined date range filter         | `"LAST_30_DAYS"`               |
| `startDate`       | string   | No       | Custom start date (YYYY-MM-DD)       | `"2025-01-01"`                 |
| `endDate`         | string   | No       | Custom end date (YYYY-MM-DD)         | `"2025-01-31"`                 |
| `paginationToken` | string   | No       | Token for next page of results       | `"abc123"`                     |

**Date Options**: `LAST_30_DAYS`, `CURRENT_MONTH`, `CURRENT_YEAR`, `LAST_YEAR`, `CUSTOM`

**Constraints**:

- When using `dateOption: "CUSTOM"`, both `startDate` and `endDate` must be provided
- `country` accepts an array of country enum values (see full list below)

---

## Response Schema

The API returns a union type of two ad formats:

### 1. Normal Ads (`IExtractedAdLibraryNormal`)

Standard LinkedIn ads including carousel, video, document, and job ads.

**Core Fields**:

```typescript
{
  id: string; // Unique ad identifier
  advertiserLogo: string; // URL to advertiser's logo
  advertiserName: string; // Name of advertising company
  content: string; // Main ad copy/text
  url: string; // Link to view ad in Ad Library
}
```

**Optional Fields**:

```typescript
{
  thumbnailVideoUrl?: string;      // Video thumbnail for video ads
  sponsoredTitle?: string;         // Sponsored content headline
  sponsoredDescription?: string;   // Sponsored content description
  sponsoredImageUrl?: string;      // Main sponsored content image
  carousel?: Array<{               // Carousel ad slides
    imageUrl: string;
    title: string;
  }>;
  jobTitle?: string;               // Job title for job ads
  documentPreview?: {              // Document ad preview
    name: string;
    imageUrls: string[];
  };
}
```

### 2. Employer Brand Ads (`IExtractedAdLibraryEmployerBrand`)

Ads focused on employer branding and company culture.

**Core Fields**:

```typescript
{
  id: string; // Unique ad identifier
  url: string; // Link to view ad in Ad Library
  organizationName: string; // Company name
}
```

**Optional Fields**:

```typescript
{
  organizationLogoUrl?: string;   // Company logo URL
  organizationCoverUrl?: string;  // Company cover/banner image
  location?: string;              // Company location
  employeeRange?: {               // Company size
    min: number;
    max: number | null;
  };
  headline?: string;              // Ad headline
  content?: string;               // Ad description text
}
```

---

## Field Descriptions

### Common Fields

- **id**: Unique identifier for the ad in LinkedIn's ad library
- **url**: Direct link to view the full ad details on LinkedIn's ad library page
- **advertiserName / organizationName**: Name of the company running the ad
- **content**: Main text content of the advertisement

### Normal Ad Specific Fields

- **thumbnailVideoUrl**: Present only for video ads; provides preview thumbnail
- **carousel**: Array of carousel items (images + titles) for multi-image ads
- **jobTitle**: Only present when the ad promotes a job posting
- **documentPreview**: Document ads include preview images of the PDF/document pages
- **sponsoredTitle / sponsoredDescription**: Additional promoted content metadata

### Employer Brand Ad Specific Fields

- **employeeRange**: Company size range (e.g., 1-10, 11-50, 51-200, etc.)
- **organizationCoverUrl**: Large banner image representing the company
- **location**: Primary company location (city, country)

---

## Enums & Constants

### Country Codes

The API supports 200+ country codes. Common examples:

```typescript
UNITED_STATES, UNITED_KINGDOM, CANADA, AUSTRALIA,
GERMANY, FRANCE, INDIA, CHINA, JAPAN, BRAZIL,
SINGAPORE, NETHERLANDS, SWEDEN, SWITZERLAND, etc.
```

Full list available in `LinkedinServiceAdLibraryCountry` enum.

### Date Options

```typescript
enum LinkedinServiceAdLibraryDateOption {
  LAST_30_DAYS = 'last-30-days',
  CURRENT_MONTH = 'current-month',
  CURRENT_YEAR = 'current-year',
  LAST_YEAR = 'last-year',
  CUSTOM = 'custom-date-range',
}
```

---

## Example Response

### Normal Ad (Sponsored Content)

```json
{
  "items": [
    {
      "id": "971428393",
      "advertiserLogo": "https://media.licdn.com/dms/image/.../company-logo_100_100/...",
      "advertiserName": "DELIKATESSEN, Papelaria e Informática",
      "content": "https://egoi.me/075edfa Clique para ver o que preparámos para si 🙂",
      "url": "https://www.linkedin.com/ad-library/detail/971428393",
      "sponsoredTitle": "Feliz Natal e Excelente Ano Novo com a Delikatessen.pt desde 1998. Papel A4 2,38€/resma...",
      "sponsoredImageUrl": "https://media.licdn.com/dms/image/.../articleshare-shrink_1280_800/..."
    }
  ],
  "pagination": {
    "page": 1,
    "limit": 10,
    "total": null,
    "paginationToken": "next_page_token_here"
  }
}
```

### Employer Brand Ad

```json
{
  "items": [
    {
      "id": "8765432",
      "url": "https://www.linkedin.com/ad-library/detail/8765432",
      "organizationName": "Microsoft",
      "organizationLogoUrl": "https://media.licdn.com/.../microsoft_logo...",
      "organizationCoverUrl": "https://media.licdn.com/.../microsoft_cover...",
      "location": "Redmond, Washington, United States",
      "employeeRange": {
        "min": 10001,
        "max": null
      },
      "headline": "Join Our Team",
      "content": "Build the future with Microsoft. Explore career opportunities..."
    }
  ],
  "pagination": {
    "page": 1,
    "limit": 10,
    "total": null,
    "paginationToken": null
  }
}
```

---

## Best Practices

1. **Always mark optional fields with `?` in TypeScript**:

   ```typescript
   interface AdLibraryResult {
     id: string;
     content: string;
     carousel?: CarouselItem[]; // May not exist
   }
   ```

2. **Handle both ad types with union types or type guards**:

   ```typescript
   if ('advertiserName' in ad) {
     // Normal ad
   } else if ('organizationName' in ad) {
     // Employer brand ad
   }
   ```

3. **Don't treat missing optional fields as errors** - Many fields depend on:
   - Ad type (video, carousel, job, document)
   - Advertiser choices (e.g., not including employee range)
   - Data availability in LinkedIn's ad library

4. **Pagination tokens are opaque** - Don't parse or modify them; use as-is for next page

5. **Date filters** - Use predefined date options for common ranges; custom dates for specific analysis

6. **Image URLs expire** - Cache images locally if needed for long-term storage; expiration timestamps not provided

---

## Common Use Cases

### Search Recent Ads by Company

```typescript
GET /api/ad-library/search?keywords=microsoft&dateOption=LAST_30_DAYS
```

### Filter Ads by Country

```typescript
GET /api/ad-library/search?keywords=ai&country[]=UNITED_STATES&country[]=CANADA
```

### Custom Date Range Analysis

```typescript
GET /api/ad-library/search?keywords=tech&dateOption=CUSTOM&startDate=2025-01-01&endDate=2025-01-31
```

### Pagination

```typescript
GET /api/ad-library/search?keywords=marketing&paginationToken=abc123&limit=20
```
