# Profile API Documentation

Access comprehensive LinkedIn profile information including basic info, contact details, and network statistics.

> ⚠️ **Note**: Profile data availability depends on user privacy settings, connection status, and LinkedIn Premium features. Only fields listed as **Core** should be treated as always present.

---

## Query Parameters

### Profile Info

| Field                      | Type    | Required       | Description                                                 | Example                                        |
| -------------------------- | ------- | -------------- | ----------------------------------------------------------- | ---------------------------------------------- |
| `username`                 | string  | One required\* | LinkedIn username                                           | `"williamhgates"`                              |
| `url`                      | string  | One required\* | Full LinkedIn profile URL                                   | `"https://www.linkedin.com/in/williamhgates/"` |
| `includeAdditionalSummary` | boolean | No             | Include experiences, education in response (default: false) | `true`                                         |

\* **Exactly one** of these identifiers must be provided.

### Profile Contact Info

| Field      | Type   | Required       | Description               | Example                                        |
| ---------- | ------ | -------------- | ------------------------- | ---------------------------------------------- |
| `username` | string | One required\* | LinkedIn username         | `"williamhgates"`                              |
| `url`      | string | One required\* | Full LinkedIn profile URL | `"https://www.linkedin.com/in/williamhgates/"` |

\* **Exactly one** of these identifiers must be provided.

### Profile Network

| Field      | Type   | Required       | Description               | Example                                        |
| ---------- | ------ | -------------- | ------------------------- | ---------------------------------------------- |
| `username` | string | One required\* | LinkedIn username         | `"williamhgates"`                              |
| `url`      | string | One required\* | Full LinkedIn profile URL | `"https://www.linkedin.com/in/williamhgates/"` |

\* **Exactly one** of these identifiers must be provided.

---

## Response Schemas

### Profile Info (`IExtractedProfile`)

**Core Fields**:

```typescript
{
  id: string;                    // Profile ID
  urn: string;                   // Profile URN
  username: string;              // LinkedIn username
  firstName: string;             // First name
  lastName: string;              // Last name
  createdAt: string;             // Profile creation date (ISO 8601)
  headline: string;              // Professional headline
  isPremium: boolean;            // Premium subscriber status
  isInfluencer: boolean;         // LinkedIn Influencer status
  isCreator: boolean;            // LinkedIn Creator status
  isEmailRequired: boolean;      // Email required for InMail
  isHiring: boolean;             // Hiring badge status
  isOpenToWork: boolean;         // Open to work badge status
  avatar: ProfilePicture;        // Profile picture
  covers: ProfilePicture[];      // Cover images
  background: ProfilePicture;    // Background image
  badges: string;                // Badges text (e.g., "Top Voice")
  supportedLocales: Locale[];    // Supported language/country pairs
  primaryLocale: Locale;         // Primary language/country
  hashtags: string[];            // Featured hashtags
}
```

**Optional/Nullable Fields**:

```typescript
{
  birthday?: Date | null;              // Birthday (privacy-dependent)
  location?: Location | null;          // Geographic location
  privacySettings?: PrivacySettings | null; // Privacy configuration
  website?: string | null;             // Personal website
  pronouns?: string | null;            // Preferred pronouns
  status?: string | null;              // Current status message
  additionalSummary?: AdditionalSummary; // Experiences, education (if requested)
  network?: Network;                   // Connection/follower counts
}
```

### Profile Picture Structure

```typescript
{
  original: Image[] | null;      // Original uploaded image
  display: Image[];              // Display versions (multiple resolutions)
  isGeneratedOrModifiedByAI: boolean; // AI-generated/modified flag
}
```

### Profile Location

```typescript
{
  countryName: string; // Full country name
  countryCode: string; // ISO country code (e.g., "US")
  locationName: string; // Full location (e.g., "Seattle, Washington, United States")
  locationShortName: string; // Short form (e.g., "Seattle, Washington")
  countryUrn: string; // Country URN
  locationUrn: string; // Location URN
}
```

### Privacy Settings

```typescript
{
  isFollowButtonEnabled: boolean; // Follow button visibility
  isFullLastNameVisible: boolean; // Last name privacy
  requiresReferralToConnect: boolean; // Connection restrictions
  isProfilePublic: boolean; // Public profile status
  formerNameVisibility: string; // Former name visibility level
  profileViewMode: string; // Who can see profile viewers
  readReceiptEnabled: boolean; // Message read receipts
  typingIndicatorEnabled: boolean; // Typing indicator in messages
  broadcastProfileChanges: boolean; // Broadcast updates to network
  isOpenProfile: boolean; // Open profile status
  profilePictureVisibility: string; // Profile picture visibility
  publicProfilePictureVisibility: string; // Public profile picture visibility
  namePronunciationVisibility: string; // Name pronunciation visibility
  pronounVisibility: string; // Pronoun visibility
}
```

### Locale

```typescript
{
  country: string; // Country code (e.g., "US")
  language: string; // Language code (e.g., "en")
}
```

### Profile Contact Info (`IExtractedProfileContactInfo`)

**Core Fields**:

```typescript
{
  urn: string;                   // Profile URN
  username: string;              // LinkedIn username
  firstName: string;             // First name
  lastName: string;              // Last name
  address: string;               // Full address
  phoneNumbers: PhoneNumber[];   // Phone numbers
  messengers: Messenger[];       // Messenger handles
  websites: Website[];           // Personal websites
  birthday: Date;                // Birthday information
}
```

**Nullable Fields**:

```typescript
{
  emailAddress: string | null; // Email (often hidden for privacy)
}
```

### Phone Number

```typescript
{
  phoneNumber: string; // Phone number
  type: string; // Type (e.g., "MOBILE", "WORK")
}
```

### Messenger

```typescript
{
  username: string; // Messenger username/handle
  platform: string; // Platform (e.g., "SKYPE", "WECHAT")
}
```

### Website

```typescript
{
  url: string; // Website URL
  category: string; // Category (e.g., "BLOG", "PORTFOLIO", "COMPANY")
}
```

### Profile Network (`IExtractedProfileNetwork`)

**Core Fields**:

```typescript
{
  totalConnections: number; // Total connection count
  totalFollowers: number; // Total follower count
}
```

---

## Field Descriptions

### Profile Info Fields

- **id**: Numeric profile identifier
- **urn**: Full LinkedIn URN for API operations
- **username**: URL-friendly username (from `linkedin.com/in/{username}`)
- **createdAt**: When profile was created on LinkedIn
- **headline**: Professional tagline (max ~220 characters)
- **isPremium**: True for Premium, Premium Career, or Sales Navigator subscribers
- **isInfluencer**: True for LinkedIn Influencers (invitation-only program)
- **isCreator**: True for LinkedIn Creator mode users
- **isHiring**: True when user displays "Hiring" badge
- **isOpenToWork**: True when user displays "Open to Work" badge
- **badges**: Text representation of badges (e.g., "Top Voice")
- **hashtags**: Featured hashtags on profile (max 5)
- **supportedLocales**: Languages user supports (can be multiple)
- **primaryLocale**: User's primary language and country

### Privacy-Dependent Fields

- **birthday**: Often null due to privacy settings
- **location**: Null if user hides location
- **privacySettings**: Only visible to profile owner
- **website**: Null if not provided
- **pronouns**: Null if not set
- **status**: Custom status message (rarely used)

### Additional Summary

When `includeAdditionalSummary: true`:

- **additionalSummary.about**: Profile "About" section
- **additionalSummary.experiences**: Work history (top 3 by default)
- **additionalSummary.educations**: Education history (top 2 by default)
- Both have `hasMore` flag indicating if more data exists

### Contact Info Fields

- **emailAddress**: Almost always null due to privacy; use InMail instead
- **address**: Often empty string if not public
- **phoneNumbers**: Empty array if hidden
- **messengers**: Messenger handles (Skype, WeChat, etc.)
- **websites**: Personal/company websites with categorization
- **birthday**: Date object with month, day, year (all nullable)

### Network Fields

- **totalConnections**: May show "500+" for privacy; exact count for 1st connections
- **totalFollowers**: Public follower count

---

## Example Responses

### Profile Info (with Additional Summary)

```json
{
  "id": "251749025",
  "urn": "urn:li:fsd_profile:ACoAAA8BYqEBCGLg_vT_ca6mMEqkpp9nVffJ3hc",
  "username": "williamhgates",
  "firstName": "Bill",
  "lastName": "Gates",
  "createdAt": "2013-05-02T19:09:40.840Z",
  "headline": "Chair, Gates Foundation and Founder, Breakthrough Energy",
  "isPremium": true,
  "isInfluencer": true,
  "isCreator": true,
  "isEmailRequired": false,
  "isHiring": false,
  "isOpenToWork": false,
  "avatar": {
    "isGeneratedOrModifiedByAI": false,
    "display": [...],
    "original": null
  },
  "covers": [],
  "background": {
    "isGeneratedOrModifiedByAI": false,
    "display": [...],
    "original": null
  },
  "badges": "Top Voice",
  "supportedLocales": [
    { "country": "US", "language": "en" }
  ],
  "primaryLocale": { "country": "US", "language": "en" },
  "hashtags": ["#books", "#climatechange", "#healthcare", "#innovation", "#sustainability"],
  "birthday": null,
  "location": {
    "countryName": "United States",
    "countryCode": "US",
    "locationName": "Seattle, Washington, United States",
    "locationShortName": "Seattle, Washington",
    "countryUrn": "urn:li:fsd_geo:103644278",
    "locationUrn": "urn:li:fsd_geo:104116203"
  },
  "privacySettings": { ... },
  "website": "https://gatesnot.es/tgn",
  "pronouns": null,
  "status": null,
  "additionalSummary": {
    "about": "Chair of the Gates Foundation. Founder of Breakthrough Energy...",
    "experiences": {
      "data": [
        {
          "title": "Co-chair",
          "companyName": "Gates Foundation",
          "companyUrn": "urn:li:fsd_company:8736",
          "companyLogo": [...],
          "startDate": { "month": null, "year": 2000, "day": null },
          "duration": "26 yrs"
        }
      ],
      "hasMore": false
    },
    "educations": {
      "data": [
        {
          "schoolName": "Harvard University",
          "startDate": { "month": null, "year": 1973, "day": null },
          "endDate": { "month": null, "year": 1975, "day": null },
          "schoolLogo": [...],
          "schoolUrn": "urn:li:fsd_company:1646"
        }
      ],
      "hasMore": false
    }
  },
  "network": {
    "totalConnections": 8,
    "totalFollowers": 39415030
  }
}
```

### Profile Contact Info

```json
{
  "urn": "ACoAAA8BYqEBCGLg_vT_ca6mMEqkpp9nVffJ3hc",
  "username": "williamhgates",
  "firstName": "Bill",
  "lastName": "Gates",
  "address": "",
  "emailAddress": null,
  "phoneNumbers": [],
  "messengers": [],
  "websites": [
    {
      "url": "https://gatesnot.es/sourcecode-li",
      "category": "BLOG"
    }
  ],
  "birthday": null
}
```

### Profile Network

```json
{
  "totalConnections": 8,
  "totalFollowers": 39415030
}
```

---

## Best Practices

1. **Always check nullable fields**:

   ```typescript
   const location = profile.location?.locationName || 'Location not specified';
   const email = profile.contactInfo.emailAddress || 'Not publicly available';
   ```

2. **Use `includeAdditionalSummary` strategically**:
   - Set to `false` for profile cards/lists (faster)
   - Set to `true` for full profile pages
   - Summary includes top experiences and educations only

3. **Handle privacy-respecting fallbacks**:
   - Birthday almost always null
   - Email almost always null
   - Phone numbers usually empty
   - Connection count may show "500+" for non-connections

4. **Image expiration** - All image URLs have `expiredAt` timestamps; cache appropriately

5. **Multi-resolution images** - Choose appropriate resolution for your UI:
   - Thumbnails: 100x100
   - Cards: 200x200
   - Profile pages: 400x400
   - High-res: 800x800

6. **AI-generated avatars** - Check `isGeneratedOrModifiedByAI` flag for disclosure requirements

7. **Locale handling** - Use `primaryLocale` for default language, `supportedLocales` for multi-language profiles

8. **URN vs username**:
   - Use `username` for human-readable URLs
   - Use `urn` for API operations
   - Store both for flexibility

---

## Common Use Cases

### Get Basic Profile

```typescript
GET /api/profile?username=williamhgates
```

### Get Full Profile with Work History

```typescript
GET /api/profile?username=williamhgates&includeAdditionalSummary=true
```

### Get Contact Information

```typescript
GET /api/profile/contact?url=https://www.linkedin.com/in/williamhgates/
```

### Get Network Stats

```typescript
GET /api/profile/network?username=williamhgates
```

### Extract Username from URL

```typescript
// From: https://www.linkedin.com/in/williamhgates/
const username = url.split('/in/')[1].replace('/', '');
GET /api/profile?username=${username}
```

### Display Profile with Fallbacks

```typescript
const displayName = `${profile.firstName} ${profile.lastName}`;
const location = profile.location?.locationShortName || 'Unknown location';
const connections = profile.network?.totalConnections || 0;
const followers = profile.network?.totalFollowers || 0;
```
