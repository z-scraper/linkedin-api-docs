# Profile Activity API Documentation

Access a user's LinkedIn activity including posts, comments, reactions, videos, images, and documents they've shared.

> ⚠️ **Note**: Activity data availability depends on user privacy settings, connection status, and whether content has been deleted. Only fields listed as **Core** should be treated as always present.

---

## Query Parameters

### All Profile Activity Endpoints

All activity endpoints (`/profile/posts`, `/profile/comments`, `/profile/reactions`, `/profile/videos`, `/profile/images`, `/profile/documents`) use the same query parameters:

| Field             | Type   | Required       | Description                  | Example                                                        |
| ----------------- | ------ | -------------- | ---------------------------- | -------------------------------------------------------------- |
| `username`        | string | One required\* | LinkedIn username            | `"williamhgates"`                                              |
| `url`             | string | One required\* | Full LinkedIn profile URL    | `"https://www.linkedin.com/in/williamhgates/"`                 |
| `urn`             | string | One required\* | Profile URN                  | `"urn:li:fsd_profile:ACoAAA8BYqEBCGLg_vT_ca6mMEqkpp9nVffJ3hc"` |
| `page`            | number | No             | Page number (default: 1)     | `1`                                                            |
| `limit`           | number | No             | Items per page (default: 10) | `10`                                                           |
| `paginationToken` | string | No             | Token for next page          | `"token123"`                                                   |

\* **Exactly one** of these identifiers must be provided.

---

## Response Schemas

### Post (`IExtractedProfileActivityPost`)

**Core Fields**:

```typescript
{
  id: string; // Post ID
  urn: string; // Post URN
  content: string; // Post text content
}
```

**Optional Fields**:

```typescript
{
  shareUrn?: string;       // Share URN for reposts
  author?: {               // Post author
    name: string;
    headline?: string;
    profilePicture?: Image[];
  };
  stats?: {                // Engagement metrics
    totalReactions: number;
    totalComments: number;
    totalShares: number | null;
    reactionTypes: Record<string, number>; // e.g., { "LIKE": 488, "EMPATHY": 42 }
  };
  sharePost?: Post;        // Original post (if this is a share)
  job?: JobPost;           // Job posting data
  celebration?: Celebration; // Career milestones
  poll?: Poll;             // Poll data
  document?: Document;     // Document attachment
  serviceRequest?: ServiceRequest; // Service request
  video?: Video;           // Video content
  medias?: Image[];        // Image attachments
}
```

### Post Author

```typescript
{
  name: string;            // Author name
  headline?: string;       // Author headline/title
  profilePicture?: Image[]; // Author profile picture
}
```

### Post Stats

```typescript
{
  totalReactions: number; // Total reaction count
  totalComments: number; // Total comment count
  totalShares: number | null; // Total share count (may be null)
  reactionTypes: Record<string, number>; // Breakdown by type
}
```

### Video Post

```typescript
{
  urn: string;             // Video URN
  streams: VideoStream[];  // Video streams at different qualities
  durationSeconds?: number; // Video length in seconds
  aspectRatio?: number;    // Aspect ratio (e.g., 1.777 for 16:9)
  thumbnail?: Image[];     // Video thumbnail images
  adaptStreams?: {         // Adaptive streaming URLs
    HLS?: AdaptStream;     // HLS stream
    DASH?: AdaptStream;    // DASH stream
  };
}
```

### Video Stream

```typescript
{
  mediaType: string; // MIME type (e.g., "video/mp4")
  bitRate: number; // Bitrate in bps
  width: number; // Video width in pixels
  height: number; // Video height in pixels
  size: number; // File size in bytes
  url: string; // Streaming URL
  expiresAt: string; // URL expiration timestamp
}
```

### Poll Post

```typescript
{
  question: string;        // Poll question
  options: PollOption[];   // Poll choices
  totalVotes: number;      // Total votes cast
  remainingDuration: string; // Time remaining (e.g., "2 days left")
  isMultiSelect: boolean;  // Allow multiple selections
  isClosed: boolean;       // Poll closed status
}
```

### Poll Option

```typescript
{
  text: string; // Option text
  voteCount: number; // Votes for this option
}
```

### Job Post

```typescript
{
  title: string;           // Job title
  location: string;        // Job location
  workplaceType: string;   // e.g., "Remote", "On-site", "Hybrid"
  companyName: string;     // Hiring company
  companyLogo?: Image[];   // Company logo
  companyUrn?: string;     // Company URN
}
```

### Celebration Post

```typescript
{
  title: string;           // Celebration title (e.g., "Work Anniversary")
  medias?: Image[];        // Celebration images
}
```

### Document Post

```typescript
{
  id: string;              // Document ID
  title: string;           // Document title
  url: string;             // Document URL
  expiredAt: string;       // URL expiration
  totalPages?: number;     // Page count
  previewImage?: PreviewImage[]; // Preview images
}
```

### Service Request Post

```typescript
{
  title: string;           // Service request title
  description?: string;    // Request description
  location?: string;       // Service location
  detailUrl?: string;      // Detail page URL
}
```

### Comment (`IExtractedProfileActivityComment`)

**Core Fields**:

```typescript
{
  id: string; // Comment ID
  urn: string; // Comment URN
  content: string; // Comment text
  post: Post; // Associated post
  isEdited: boolean; // Edit status
  createdAt: string; // ISO 8601 timestamp
}
```

**Optional Fields**:

```typescript
{
  stats?: {                // Engagement metrics
    totalReactions: number;
    totalComments: number;
    totalShares: number | null;
    reactionTypes: Record<string, number>;
  };
}
```

### Reaction (`IExtractedProfileActivityReaction`)

**Core Fields**:

```typescript
{
  reactionType: string; // Reaction type (LIKE, CELEBRATE, etc.)
}
```

**Optional Fields**:

```typescript
{
  post?: Post;             // Reacted post
  comment?: Comment;       // Reacted comment (if reaction is on comment)
}
```

### Image (`IExtractedProfileActivityImage`)

**Core Fields**:

```typescript
{
  id: string;              // Image activity ID
  urn: string;             // Image activity URN
  medias: Image[];         // Image files (multiple resolutions)
}
```

**Optional Fields**:

```typescript
{
  duration?: string;       // Time ago text (e.g., "1 week ago")
}
```

### Document (`IExtractedProfileActivityDocument`)

**Core Fields**:

```typescript
{
  id: string; // Document ID
  urn: string; // Document URN
  title: string; // Document title
  url: string; // Document URL
  expiredAt: string; // URL expiration timestamp
}
```

**Optional Fields**:

```typescript
{
  totalPages?: number;     // Page count
  previewImage?: PreviewImage[]; // Preview thumbnails
}
```

### Video (`IExtractedProfileActivityVideo`)

**Core Fields**:

```typescript
{
  id: string; // Video ID
  url: string; // Video page URL
  title: string; // Video title
}
```

**Optional Fields**:

```typescript
{
  durationSeconds?: number; // Video length
  createdAt?: string;      // Time ago text
  thumbnail?: Image[];     // Video thumbnail
  stats?: PostStats;       // Engagement metrics
}
```

---

## Field Descriptions

### Activity Types

- **Posts**: All LinkedIn posts (text, images, videos, polls, jobs, documents)
- **Comments**: Comments made by user on posts
- **Reactions**: Posts/comments the user reacted to
- **Videos**: Video-specific view with playback metadata
- **Images**: Image-specific view (single or carousel posts)
- **Documents**: PDF/document shares

### Post Content Types

Posts can contain multiple content types:

- **Text only**: Just `content` field
- **Images**: `medias` array
- **Video**: `video` object with streams
- **Document**: `document` object with preview
- **Poll**: `poll` object with options
- **Job**: `job` object with job details
- **Service Request**: `serviceRequest` object
- **Celebration**: `celebration` for milestones
- **Share**: `sharePost` for reshared content

### Video Fields

- **streams**: Array of video qualities (720p, 640p, 360p)
- **adaptStreams**: HLS and DASH adaptive streaming URLs
- **durationSeconds**: Millisecond precision (e.g., 119166 = ~119 seconds)
- **expiresAt**: Video URLs expire; refresh via API before expiration

### Engagement Metrics

- **totalShares**: May be null (LinkedIn doesn't always provide)
- **reactionTypes**: Keys are reaction names, values are counts
- Possible reactions: LIKE, CELEBRATE, SUPPORT, LOVE, INSIGHTFUL, FUNNY, APPRECIATION, EMPATHY, PRAISE, INTEREST, ENTERTAINMENT

---

## Example Responses

### Post with Video

```json
{
  "id": "7401683203205566464",
  "urn": "urn:li:activity:7401683203205566464",
  "content": "Asha and her team have done an incredible job...",
  "shareUrn": "urn:li:share:7401683202635051008",
  "author": {
    "name": "Bill Gates",
    "headline": "Chair, Gates Foundation and Founder, Breakthrough Energy",
    "profilePicture": [...]
  },
  "stats": {
    "totalReactions": 569,
    "totalComments": 67,
    "totalShares": 25,
    "reactionTypes": {
      "LIKE": 488,
      "EMPATHY": 42,
      "PRAISE": 27,
      "APPRECIATION": 7,
      "INTEREST": 5
    }
  },
  "sharePost": {
    "id": "7401608040224862208",
    "content": "Happy GivingTuesday! ...",
    "video": {
      "urn": "urn:li:digitalmediaAsset:D5605AQHWN6YfYsuwmQ",
      "streams": [
        {
          "mediaType": "video/mp4",
          "bitRate": 1093368,
          "width": 1280,
          "height": 720,
          "size": 0,
          "url": "https://dms.licdn.com/playlist/vid/...",
          "expiresAt": "2025-12-10T07:00:00.000Z"
        }
      ],
      "aspectRatio": 1.7777778,
      "durationSeconds": 119166,
      "thumbnail": [...],
      "adaptStreams": {
        "HLS": {
          "mediaType": "application/vnd.apple.mpegURL",
          "bitRate": 504058,
          "url": "https://dms.licdn.com/playlist/vid/dynamic/...",
          "expiresAt": "2025-12-10T07:00:00.000Z"
        }
      }
    }
  }
}
```

### Comment

```json
{
  "id": "7387304651227947008",
  "urn": "urn:li:fsd_comment:(7387304651227947008,urn:li:ugcPost:7387302537114152960)",
  "content": "Here is the science behind fission and fusion: https://gatesnot.es/47nVtPw",
  "post": {
    "id": "7387304655309033472",
    "content": "Next-generation nuclear power plants...",
    "author": { ... },
    "stats": { ... }
  },
  "isEdited": false,
  "createdAt": "2025-10-24T01:51:18.337Z",
  "stats": {
    "totalReactions": 139,
    "totalComments": 25,
    "totalShares": 0,
    "reactionTypes": {
      "LIKE": 122,
      "INTEREST": 7,
      "APPRECIATION": 4
    }
  }
}
```

### Reaction

```json
{
  "reactionType": "LIKE",
  "post": {
    "id": "7401349572201136128",
    "content": "Next-generation nuclear power plants...",
    "author": { ... },
    "stats": { ... }
  }
}
```

### Image Activity

```json
{
  "id": "7399198808980762624",
  "urn": "urn:li:activity:7399198808980762624",
  "medias": [
    {
      "height": 782,
      "width": 656,
      "url": "https://media.licdn.com/dms/image/.../feedshare-shrink_800/...",
      "expiredAt": "2025-12-25T00:00:00.000Z"
    }
  ],
  "duration": "1 week ago"
}
```

### Document Activity

```json
{
  "id": "D561FAQGvgR93TpEbIg",
  "urn": "urn:li:digitalmediaAsset:D561FAQGvgR93TpEbIg",
  "title": "What Will Funding for The Global Fund Support",
  "url": "https://media.licdn.com/dms/document/media/.../feedshare-document-url-metadata-scrapper-pdf/...",
  "expiredAt": "2025-12-10T07:00:00.000Z",
  "totalPages": 6,
  "previewImage": [
    {
      "width": 385,
      "height": 481,
      "imageUrls": [
        "https://media.licdn.com/dms/image/.../feedshare-document-cover-images_480/...",
        "https://media.licdn.com/dms/image/.../feedshare-document-cover-images_480/...",
        "https://media.licdn.com/dms/image/.../feedshare-document-cover-images_480/..."
      ]
    }
  ]
}
```

### Video Activity

```json
{
  "id": "7400589347151990784",
  "url": "https://www.linkedin.com/feed/update/urn:li:activity:7400589347151990784",
  "title": "I hope you find something here that sparks your interest.",
  "thumbnail": [...],
  "createdAt": "3 day ago",
  "durationSeconds": 58,
  "stats": {
    "totalReactions": 2639,
    "totalComments": 301,
    "reactionTypes": {
      "LIKE": 2370,
      "EMPATHY": 149,
      "INTEREST": 57
    },
    "totalShares": null
  }
}
```

---

## Field Descriptions

### Post Fields

- **content**: Main post text; may include hashtags, mentions, URLs
- **shareUrn**: Present for shared posts; used for reposts endpoint
- **sharePost**: Full original post data when user reshares
- **author**: May be omitted in activity feed context (user is implied author)

### Content-Specific Fields

- **job**: Present when post promotes a job opening
- **celebration**: Present for career milestones (work anniversary, new job, etc.)
- **poll**: Present when post contains a poll
- **document**: Present when post contains PDF/document
- **serviceRequest**: Present when post is a service request
- **video**: Present when post contains video
- **medias**: Present for image posts (single or carousel)

### Video Streaming

- **streams**: Direct download URLs at different resolutions
- **adaptStreams.HLS**: For iOS/Safari playback (`.m3u8`)
- **adaptStreams.DASH**: For modern browsers (`.mpd`)
- **expiresAt**: All video URLs expire; plan for refresh

### Poll Fields

- **isMultiSelect**: True if users can select multiple options
- **isClosed**: True when poll has ended
- **remainingDuration**: Human-readable time left (e.g., "2 days left")

### Document Fields

- **url**: Direct link to PDF/document (expires)
- **previewImage**: Multiple resolutions of page previews
- **previewImage[].imageUrls**: Array of page previews (page 0, 1, 2...)

### Comment vs Reaction

- **Comments**: Full comments with content and engagement
- **Reactions**: Just shows which posts/comments user reacted to
- Reactions include the full post/comment data for context

---

## Best Practices

1. **Separate activity types for better UX**:
   - Use `/profile/videos` for video portfolio
   - Use `/profile/images` for image gallery
   - Use `/profile/posts` for full feed

2. **Handle video URLs carefully**:
   - Check `expiresAt` before playback
   - Use HLS for iOS, DASH for web
   - Fallback to direct streams if adaptive streaming fails

3. **Poll display logic**:

   ```typescript
   if (post.poll) {
     if (post.poll.isClosed) {
       // Show results only
     } else {
       // Show voting interface + remaining time
     }
   }
   ```

4. **Image handling**:
   - For thumbnails: Use smallest resolution (160px, 20px)
   - For previews: Use medium (480px, 800px)
   - For lightbox: Use largest (1280px, 2048px)

5. **Reaction type aggregation**:

   ```typescript
   const topReactions = Object.entries(stats.reactionTypes)
     .sort((a, b) => b[1] - a[1])
     .slice(0, 3); // Top 3 reactions
   ```

6. **Handle missing stats** - `stats` may be undefined for older content

7. **SharePost recursion** - SharedPost can itself contain a sharePost (rare but possible)

8. **Document preview pages** - Each `previewImage` object represents a different resolution, each with array of page images

---

## Common Use Cases

### Get User's Recent Posts

```typescript
GET /api/profile/posts?username=williamhgates&limit=20
```

### Load Video Portfolio

```typescript
GET /api/profile/videos?username=influencer&page=1&limit=15
```

### Fetch Image Gallery

```typescript
GET /api/profile/images?url=https://www.linkedin.com/in/photographer/
```

### Get User's Comments

```typescript
GET /api/profile/comments?urn=urn:li:fsd_profile:ACoAAA8BYqEBCGLg_vT_ca6mMEqkpp9nVffJ3hc
```

### Find What User Reacted To

```typescript
GET /api/profile/reactions?username=williamhgates&limit=50
```

### Load Shared Documents

```typescript
GET /api/profile/documents?username=researcher&page=1
```

### Paginate Through Activity

```typescript
// First page
GET /api/profile/posts?username=user&limit=10

// Next page using token
GET /api/profile/posts?username=user&limit=10&paginationToken=abc123
```
