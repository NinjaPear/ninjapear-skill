# NinjaPear Monitor API Reference

The Monitor API lets you track company updates (blog posts, X/Twitter posts, website changes) and consume them via RSS.

## Concepts

- **Feed**: A container for monitored companies. Can be public or private. Has an RSS URL.
- **Target**: A company within a feed. Each target has its own monitoring settings.
- **Baseline**: When a target is first added, NinjaPear captures a baseline snapshot. Updates appearing after the baseline are treated as new. `is_baseline_complete` indicates this status.
- **Suspension**: Feeds can be suspended (manually or due to insufficient credits). Suspended feeds stop polling.

**Path alias:** Every Monitor API route is also available without the `/monitor/` prefix -- `/api/v1/feeds*` is an alias for `/api/v1/monitor/feeds*` (e.g., `GET /api/v1/feeds` works identically to `GET /api/v1/monitor/feeds`). Examples below use the canonical `/monitor/feeds*` form.

## Pricing

| Operation | Cost |
|-----------|------|
| Create feed | 3 credits (one-time) |
| All other feed/target CRUD | FREE |
| Per-target polling costs (recurring): | |
| - Blog post pull | 1 credit |
| - Website monitoring pull | 1 credit |
| - X/Twitter post pull | 2 credits |

A target with all 3 sources enabled costs 4 credits per pull. The `frequency_days` setting controls how often targets are polled (1-30 days, default 7).

## Feed CRUD

### Create Feed

`POST /api/v1/monitor/feeds` | 3 credits

```json
{
  "name": "Competitor Watch",
  "is_public": false,
  "email_notifications": "on_updates",
  "targets": [
    {
      "website_url": "https://stripe.com",
      "settings": {
        "monitor_blog": true,
        "monitor_x": true,
        "monitor_website": true,
        "frequency_days": 7
      }
    }
  ]
}
```

Requires at least 1 target. Each target's website must be reachable (HTTP 2xx). At least 1 monitor setting must be true per target.

Returns: Feed object with `id`, `rss_url`, and `targets` array.

### List Feeds

`GET /api/v1/monitor/feeds` | FREE

Returns `{ "feeds": [...] }` with Feed summary objects (id, name, is_public, is_suspended, suspension_reason, rss_url, email_notifications, created_at, target_count).

### Describe Feed

`GET /api/v1/monitor/feeds/{feed_id}` | FREE

Returns full Feed object including `targets` array with per-target details.

### Update Feed

`PATCH /api/v1/monitor/feeds/{feed_id}` | FREE

Updatable fields:
- `name` (string)
- `is_public` (bool)
- `is_suspended` (bool) -- suspend or resume
- `suspension_reason` (string) -- default "manual"
- `email_notifications` ("on_updates" or "skip")

At least 1 field required.

### Delete Feed

`DELETE /api/v1/monitor/feeds/{feed_id}` | FREE

Returns `{ "message": "Feed deleted." }`

## Target CRUD

### Add Target

`POST /api/v1/monitor/feeds/{feed_id}/targets` | FREE

```json
{
  "website_url": "https://shopify.com",
  "settings": {
    "monitor_blog": true,
    "monitor_x": true,
    "monitor_website": false,
    "frequency_days": 14
  }
}
```

Returns Target object with `id`, `website_url`, `settings`, `last_polled_at`, `is_baseline_complete`, `created_at`.

### Update Target Settings

`PATCH /api/v1/monitor/feeds/{feed_id}/targets/{target_id}` | FREE

```json
{
  "settings": {
    "frequency_days": 3,
    "monitor_website": true
  }
}
```

Partial update -- only provided settings fields are changed.

### Remove Target

`DELETE /api/v1/monitor/feeds/{feed_id}/targets/{target_id}` | FREE

Returns `{ "message": "Target deleted." }`

## Target Settings

| Field | Type | Default | Description |
|-------|------|---------|-------------|
| `monitor_blog` | bool | true | Monitor blog/RSS posts |
| `monitor_x` | bool | true | Monitor X/Twitter posts |
| `monitor_website` | bool | true | Monitor website page changes |
| `frequency_days` | integer | 7 | Poll frequency (1-30 days) |

## Consuming the RSS Feed

`GET /api/v1/monitor/feeds/{feed_id}/rss.xml` | FREE

- Public feeds: No auth required
- Private feeds: Requires `?token=...` query parameter (provided in `rss_url` field)

Returns standard RSS 2.0 XML. Each `<item>` has:

| Element | Description |
|---------|-------------|
| `<title>` | Update title (prefixed with company name) |
| `<link>` | Original content URL |
| `<guid>` | Unique ID |
| `<pubDate>` | Publication timestamp (RFC 2822) |
| `<category>` | `blog`, `x`, `website update`, `website new page`, or `website unreachable` |
| `<dc:creator>` | Company name |
| `<description>` | Update summary/excerpt |
| `<enclosure>` | Optional image (url, length, type attributes) |

## Common Workflows

### Set up competitor monitoring

```python
# 1. Create feed with initial competitors (3 credits)
feed = monitor_api.create_feed(CreateFeedRequest(
    name="Competitors",
    email_notifications="on_updates",
    targets=[
        CreateFeedRequestTargetsInner(website_url="https://competitor1.com"),
        CreateFeedRequestTargetsInner(website_url="https://competitor2.com"),
    ]
))

# 2. Subscribe to the RSS feed in your RSS reader
print(f"Add this to your RSS reader: {feed.rss_url}")

# 3. Add more competitors later (FREE)
monitor_api.add_target(feed.id, AddTargetRequest(
    website_url="https://competitor3.com",
    settings={"frequency_days": 3}  # Check every 3 days
))
```

### Reduce monitoring costs

```python
# Lower frequency for less important targets
monitor_api.update_target(feed_id, target_id, UpdateTargetRequest(
    settings={"frequency_days": 30}  # Monthly instead of weekly
))

# Disable expensive X/Twitter monitoring
monitor_api.update_target(feed_id, target_id, UpdateTargetRequest(
    settings={"monitor_x": False}  # Save 2 credits per pull
))

# Suspend feed temporarily (stops all polling)
monitor_api.update_feed(feed_id, UpdateFeedRequest(is_suspended=True))
```
