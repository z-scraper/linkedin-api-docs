# Metadata Filters

The LinkedIn Data API provides **13 metadata endpoints** that return valid filter values for building precise audience segments in your searches.

All metadata endpoints share the same structure:

> **Every metadata endpoint requires a `search` parameter** — a typeahead query to autocomplete valid values.

## Common parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `search` | string | required | Search query to autocomplete values (e.g. a city or skill name) |

## Common response

Each endpoint returns a plain array (no pagination envelope):

```json
[
  { "id": "1", "name": "Software Development", "trackingUrn": "urn:li:fsd_tracking:1", "entityUrn": "urn:li:fsd_industry:1" }
]
```

---

## Endpoints

| Endpoint | Returns |
|----------|---------|
| [`/search/metadata/location`](search-metadata.md#location) | Location/geo values |
| [`/search/metadata/industry`](search-metadata.md#industry) | Industry values |
| [`/search/metadata/job-function`](search-metadata.md#job-function) | Job function values |
| [`/search/metadata/skill`](search-metadata.md#skill) | Skill values |
| [`/search/metadata/degree`](search-metadata.md#degree) | Degree values |
| [`/search/metadata/credential`](search-metadata.md#credential) | Credential values |
| [`/search/metadata/field-of-study`](search-metadata.md#field-of-study) | Field of study values |
| [`/search/metadata/service-category`](search-metadata.md#service-category) | Service category values |
| [`/search/metadata/product-category`](search-metadata.md#product-category) | Product category values |
| [`/search/metadata/organization-product`](search-metadata.md#organization-product) | Organization product values |
| [`/search/metadata/gender`](search-metadata.md#gender) | Gender values |
| [`/search/metadata/race`](search-metadata.md#race) | Race values |
| [`/search/metadata/sexual-orientation`](search-metadata.md#sexual-orientation) | Sexual orientation values |

---

## `GET /search/metadata/location` {#location}

Get location values to build precise geo filters — target prospects by city, region, or country.

**Example Response**

```json
[
  { "id": "90000084", "trackingUrn": "urn:li:fsd_tracking:90000084", "entityUrn": "urn:li:fsd_geo:90000084", "name": "San Francisco Bay Area", "countryCode": "us" }
]
```

---

## `GET /search/metadata/industry` {#industry}

Get industry values to segment prospects by the industries they work in.

**Example Response**

```json
[
  { "id": "1", "trackingUrn": "urn:li:fsd_tracking:1", "entityUrn": "urn:li:fsd_industry:1", "name": "Software Development" }
]
```

---

## `GET /search/metadata/job-function` {#job-function}

Get job function values to segment prospects by role and function.

**Example Response**

```json
[
  { "id": "1", "trackingUrn": "urn:li:fsd_tracking:1", "entityUrn": "urn:li:fsd_jobFunction:1", "name": "Engineering" }
]
```

---

## `GET /search/metadata/skill` {#skill}

Get skill values to target prospects and candidates by specific skills.

---

## `GET /search/metadata/degree` {#degree}

Get degree values to segment by education level.

---

## `GET /search/metadata/credential` {#credential}

Get credential values to target by certification.

---

## `GET /search/metadata/field-of-study` {#field-of-study}

Get field-of-study values to segment by academic focus.

---

## `GET /search/metadata/service-category` {#service-category}

Get service-category values to target service providers.

---

## `GET /search/metadata/product-category` {#product-category}

Get product-category values to target products and services.

---

## `GET /search/metadata/organization-product` {#organization-product}

Get organization-product values to target products by offering organization.

---

## `GET /search/metadata/gender` {#gender}

Get gender values for audience segmentation.

---

## `GET /search/metadata/race` {#race}

Get race values for audience segmentation.

---

## `GET /search/metadata/sexual-orientation` {#sexual-orientation}

Get sexual-orientation values for audience segmentation.

---

## Best Practices

1. **Use metadata before search** — call the metadata endpoint with a partial name, then pass the returned `id`/`entityUrn` into your search filters for precise matching.
2. **No pagination** — metadata returns a plain array. Query with enough of the name to narrow results.
3. **Store values** — cache the metadata values (they change rarely) to avoid repeated calls.
