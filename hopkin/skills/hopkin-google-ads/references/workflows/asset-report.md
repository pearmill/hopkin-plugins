# Asset Report

## Overview
Analyze individual asset performance across hierarchy levels — RSA headline/description effectiveness, PMax asset group creative performance, and account-wide asset analysis. Identify top-performing assets, underperformers, policy issues, and creative optimization opportunities.

## Primary Tool
- `google_ads_get_asset_report` — Multi-level asset performance with metrics, performance labels (Demand Gen/App assets only), optional conversion breakdowns, and optional change history

## Hierarchy Levels
- **AD_GROUP** — RSA/App/Demand Gen assets via `ad_group_ad_asset_view`. Includes `performance_label`, which is only meaningful for Demand Gen and App assets (BEST, GOOD, LOW, LEARNING, PENDING) — RSA assets always return NOT_APPLICABLE since Google retired Search/Display labels in September 2026. Also queries `ad_group_asset` to fill gaps for non-RSA asset types.
- **CAMPAIGN** — Standard campaign assets (`campaign_asset`) + PMax asset groups (`asset_group_asset`). Specifying CAMPAIGN automatically includes ASSET_GROUP queries.
- **CUSTOMER** — Account-wide assets (`customer_asset`)
- **ASSET_GROUP** — PMax asset groups only (`asset_group_asset`). `performance_label` is always null here — Google removed the field from the API (v22); judge PMax assets by `primary_status` and per-asset metrics

When `levels` is omitted, all levels are queried in parallel.

## Common Use Cases

### Use Case 1: RSA Asset Performance (Headlines & Descriptions)

Analyze text asset effectiveness for Responsive Search Ads. Judge effectiveness by per-asset metrics (impressions, clicks, conversions, cost) — RSA performance labels always return NOT_APPLICABLE.

```json
{
  "tool": "google_ads_get_asset_report",
  "parameters": {
    "customer_id": "1234567890",
    "date_preset": "LAST_30_DAYS",
    "levels": ["AD_GROUP"],
    "field_types": ["HEADLINE", "DESCRIPTION"],
    "order_by": "impressions",
    "limit": 50
  }
}
```

### Use Case 2: PMax Asset Performance

Analyze assets within Performance Max campaigns.

```json
{
  "tool": "google_ads_get_asset_report",
  "parameters": {
    "customer_id": "1234567890",
    "date_preset": "LAST_30_DAYS",
    "levels": ["CAMPAIGN"],
    "order_by": "cost",
    "limit": 50
  }
}
```

### Use Case 3: All Assets Overview

Broad view of asset performance across the entire account.

```json
{
  "tool": "google_ads_get_asset_report",
  "parameters": {
    "customer_id": "1234567890",
    "date_preset": "LAST_30_DAYS",
    "order_by": "impressions",
    "limit": 100
  }
}
```

### Use Case 4: Specific Campaign Assets

Filter to assets associated with particular campaigns.

```json
{
  "tool": "google_ads_get_asset_report",
  "parameters": {
    "customer_id": "1234567890",
    "date_preset": "LAST_7_DAYS",
    "campaign_ids": ["123456789", "987654321"],
    "order_by": "conversions"
  }
}
```

### Use Case 5: With Conversion Breakdown

Include per-conversion-action breakdown for detailed conversion attribution.

```json
{
  "tool": "google_ads_get_asset_report",
  "parameters": {
    "customer_id": "1234567890",
    "date_preset": "LAST_30_DAYS",
    "include_conversion_breakdown": true,
    "order_by": "conversions",
    "limit": 30
  }
}
```

### Use Case 6: With Change History

Include when assets were added and last modified (useful for audits).

```json
{
  "tool": "google_ads_get_asset_report",
  "parameters": {
    "customer_id": "1234567890",
    "date_preset": "LAST_30_DAYS",
    "include_change_history": true
  }
}
```

## Output Formatting

### RSA Asset Performance Table
| Asset | Type | Field Type | Performance | Impressions | Clicks | CTR | Cost |
|-------|------|------------|-------------|-------------|--------|-----|------|
| [text] | TEXT | HEADLINE | NOT_APPLICABLE | [imp] | [clicks] | [ctr]% | $[cost] |

### Performance Label Meanings
Labels are only computed for Demand Gen and App campaign assets. RSA/Search and Display assets always return NOT_APPLICABLE (Google retired those labels in September 2026), and PMax rows have no label field at all — judge those assets by per-asset metrics instead.
- **BEST** — Top-performing asset; keep and replicate the pattern (Demand Gen/App only)
- **GOOD** — Above average performance (Demand Gen/App only)
- **LOW** — Below average; consider replacing with new copy (Demand Gen/App only)
- **LEARNING** — Insufficient data to rate; allow more time
- **PENDING** — Google has no performance information for the asset yet (e.g., still under review)
- **NOT_APPLICABLE** — No label is assigned (all RSA/Search and Display assets since September 2026)
- *(null)* — Levels where the API has no label field (PMax asset groups, campaign/customer assets)

### Asset Type Coverage
- **TEXT assets**: Headlines, descriptions, long headlines, business names
- **IMAGE assets**: Marketing images, portrait images, logos, landscape logos
- **VIDEO assets**: YouTube videos
- **EXTENSION assets**: Sitelinks, callouts, structured snippets, calls, prices, promotions

## Insights to Provide

1. **Top Performers**: Assets with the highest impressions/conversions (or the BEST label, for Demand Gen/App assets)
2. **Underperformers**: Assets with high impressions but weak CTR/conversions (or the LOW label, for Demand Gen/App assets) — recommend replacement copy
3. **Coverage Gaps**: Asset types with few assets limiting RSA rotation
4. **Policy Issues**: Assets with non-APPROVED policy status requiring attention
5. **PMax Asset Groups**: Which asset groups drive the most volume and conversions
6. **Creative Diversity**: Whether ad groups have sufficient variety in headlines/descriptions
7. **Change History**: Recently added vs long-standing assets (when `include_change_history` is used)

## Pagination

Asset reports use cursor-based pagination. For large accounts, page through results:

```json
{
  "tool": "google_ads_get_asset_report",
  "parameters": {
    "customer_id": "1234567890",
    "date_preset": "LAST_30_DAYS",
    "cursor": "<nextCursor from previous response>"
  }
}
```

## Notes

- **Video metrics are not available** — Google Ads API prohibits video metrics on asset resources
- **Conversion breakdown is opt-in** — Set `include_conversion_breakdown: true` only when per-action detail is needed; it significantly increases response size
- **Change history uses a 29-day window** — Regardless of the report date range
- **AD_GROUP level is most granular** — It's the only level that provides `performance_label`, and labels are only populated for Demand Gen and App assets
