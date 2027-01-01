---
name: hopkin-google-ads
description: Generate Google Ads account summaries, performance reports and analytics using the Hopkin Google Ads MCP. Includes prerequisite checks, authentication flow, report generation workflows, keyword and search term analysis, ad creative analysis with asset reports and ad previews, Shopping product status and performance, Merchant Center account health and prices, and developer feedback for unsupported write operations.
---

# Google Ads Reports Skill

## Introduction

This skill enables Claude to build comprehensive reports and perform analysis on Google Ads campaigns via the Hopkin Google Ads MCP. Use this skill when you need to:

- Generate performance reports across campaigns, ad groups, or individual ads
- Analyze campaign metrics, ROAS, and spending patterns
- Understand keyword performance and search term opportunities
- Track budget pacing and costs
- Analyze ad creative effectiveness

The skill provides structured workflows for common Google Ads reporting tasks, with built-in best practices for data analysis and presentation.

## Prerequisites

Before using this skill, verify that the Hopkin Google Ads MCP is configured and the user is authenticated.

### Check for MCP Availability

To verify the Hopkin Google Ads MCP is available:

1. Check for `google_ads_` prefixed tools in your available tools (e.g., `google_ads_check_auth_status`, `google_ads_list_accounts`)
2. If found, the Hopkin Google Ads MCP is properly configured

### If Hopkin Google Ads MCP Is Not Installed

If no `google_ads_` prefixed tools are available:

1. **Inform the user** that the Hopkin Google Ads MCP is required to use this skill
2. **Direct them to sign up** at https://app.hopkin.ai/?utm_source=claude-plugin&utm_medium=skill&utm_content=google-ads
3. **Provide setup instructions:**

> The Hopkin Google Ads MCP is not configured. To use this skill:
>
> 1. Sign up at **https://app.hopkin.ai/?utm_source=claude-plugin&utm_medium=skill&utm_content=google-ads**
> 2. Add the hosted MCP to your Claude configuration:
>
> ```json
> {
>   "mcpServers": {
>     "hopkin-google-ads": {
>       "type": "url",
>       "url": "https://google.mcp.hopkin.ai/mcp",
>       "headers": {
>         "Authorization": "Bearer YOUR_HOPKIN_TOKEN"
>       }
>     }
>   }
> }
> ```
>
> 3. Restart Claude after updating configuration

4. **Pause execution** until the user confirms MCP installation is complete
5. **Re-verify** MCP availability after user confirmation

### Authentication Flow

After confirming the MCP is available, authenticate the user's Google Ads account:

1. **Check auth status:** Call `google_ads_check_auth_status` to see if the user is already authenticated
2. **If not authenticated:** Inform the user that they need to connect their Google Ads account via https://app.hopkin.ai/?utm_source=claude-plugin&utm_medium=skill&utm_content=google-ads and follow the OAuth flow there

### Required Information

Before generating reports, confirm you have:

- **Customer ID** — The Google Ads account to query (format: 1234567890, without hyphens). If the user mentions a client name, use `google_ads_list_accounts` to find their account.
- **Date Range** — Time period for data (use presets like LAST_7_DAYS, LAST_30_DAYS, or custom date range)

### Manager (MCC) Accounts

Some Google Ads users manage multiple client accounts through a Manager (MCC) account. When this is the case:

- **What `login_customer_id` is:** The MCC/manager account ID used to authenticate access to a child (client) account. It tells the API which manager account is making the request on behalf of the child account.
- **How to detect if it's needed:** If `google_ads_list_accounts` returns accounts with a `managerCustomerId` field, or if `google_ads_list_mcc_child_accounts` returns results, or if the user says they manage client accounts.
- **Which tools accept it:** `google_ads_list_campaigns`, `google_ads_list_ad_groups`, `google_ads_list_ads`, `google_ads_get_insights`, `google_ads_get_account_summary`, `google_ads_get_performance_report`, `google_ads_get_geo_performance`, `google_ads_get_asset_report`, `google_ads_get_activities`, `google_ads_get_conversion_actions`, `google_ads_get_keyword_performance`, `google_ads_get_search_terms_report`, `google_ads_list_negative_keywords`, `google_ads_list_negative_keyword_lists`, `google_ads_get_auto_applied_recommendations`, `google_ads_list_keywords`, `google_ads_get_landing_page_report`, `google_ads_get_shopping_product_status`, `google_ads_get_shopping_product_report`
- **What happens without it:** Permission errors when trying to query accounts managed under an MCC. The error message will hint that `login_customer_id` is required.

## Available MCP Tools

### Authentication
- `google_ads_check_auth_status` — Check if user is authenticated; only call when another tool returns an auth error
- `google_ads_ping` — Health check; verify the MCP server is reachable
- `google_ads_get_billing_status` — Call after a tool fails with a billing error (HTTP 402): says why, gives the organization owner a link to pay, and says when to retry

### Accounts
- `google_ads_list_accounts` — List accessible Google Ads accounts; child accounts include `managerCustomerId` indicating the MCC parent
- `google_ads_list_mcc_child_accounts` — List child accounts under a Manager (MCC) account

### Campaigns
- `google_ads_list_campaigns` — List campaigns for an account. Each row also carries the campaign's serving settings: `networkSettings` under Google's names (`targetSearchNetwork` is the search partners setting, `targetContentNetwork` is the Display Network, `targetPartnerSearchNetwork` is the Google Partner Network, not search partners), `aiMax` `{ enabled, bundlingRequired }` (Search and Shopping campaigns, `null` elsewhere; Google defines `bundlingRequired` for Search only), `assetAutomation[]`, and `finalUrlExpansion` `{ status, effective, source }`, where `source` is `explicit` (the campaign's own setting), `google_default` (Google's default: off for Search, on for Performance Max) or `unset` (an AI Max Search campaign that sets nothing, so `effective` is `null`). It also carries URL tracking (`tracking_url_template`, `final_url_suffix`, `url_custom_parameters`). Shopping and retail Performance Max campaigns also carry their feed: `merchant_id` (the Merchant Center account), `feed_label` (`null` means every feed label) and `campaign_priority` (0 low, 1 medium, 2 high); a campaign with no shopping setting has none of the three keys. A `null` setting means Google returned nothing or the setting does not apply, never "off". Ad schedules are never capped, but they come back only with `include_criteria` `"summary"` (the default) or `"full"`: there, a campaign with no `adSchedules` runs at all hours, unless `warnings` names it as a campaign whose criteria could not be fetched. `include_criteria` `"none"` omits `adSchedules` from every campaign, so a missing schedule there means not fetched, never "runs at all hours". **Route "what are this campaign's network, AI Max, final URL expansion or ad schedule settings" and "did a campaign setting change" here:** it shows the current value. For when and by whom a setting changed, use `google_ads_get_activities` with `resource_type: "CAMPAIGN"`.

### Audiences
- `google_ads_list_audiences` — List audience lists (Customer Match, remarketing, rule-based, lookalike) with type, size, membership status and match rate. Filter by `type`, `membership_status` or name `search`; paginated with `nextCursor`
- `google_ads_get_audience_report` — **Performance by audience and demographic in one call:** "lookalike vs custom segment vs remarketing — which performs?" and "which age groups / genders convert?". `dimensions` (default `["AUDIENCE"]`; also `AGE_RANGE`, `GENDER`, `PARENTAL_STATUS`, `INCOME_RANGE`), `level` `AD_GROUP` (default) or `CAMPAIGN`. Audience rows overlap, so they do not add up to the ad group total (demographic buckets do). Performance Max has no rows here: for its audience signals use `google_ads_get_asset_report` with `include_audience_signals: true`

### Ad Groups
- `google_ads_list_ad_groups` — List ad groups for a campaign or account

### Ads
- `google_ads_list_ads` — List ads for an account, campaign, or ad group

### Analytics
- `google_ads_get_account_summary` — **Recommended for a quick account-level overview.** Standardized, cross-platform-comparable account totals (spend, impressions, clicks, CTR, CPC, conversions, CPA, ROAS) plus the Demand Gen Platform Comparable conversion family and a per-conversion-action breakdown, in one call. Use this whenever the user asks how an account is doing overall, for a performance summary, or for account totals over a date range; use `google_ads_get_performance_report` only when they need a level or segment breakdown.
- `google_ads_get_performance_report` — **Recommended for segmented / multi-level analysis.** Full-funnel report with funnel metrics (impressions, clicks, cost, ROAS) plus conversion breakdown by conversion action name — runs two queries in parallel. Supports segments: `date`, `device`, `ad_network_type` (for Performance Max channel breakdown)
- `google_ads_get_geo_performance` — Geographic performance breakdown by country, city, region, metro, or other geo levels. Uses `geographic_view` resource with automatic geo name resolution. Runs a parallel conversion breakdown query. **Only tool that supports geographic segments** — do not use `google_ads_get_insights` for geo data.
- `google_ads_get_insights` — Custom analytics: full control over metrics, segments, and GAQL; use when `google_ads_get_performance_report` does not cover the required custom query. Supports segments including `date`, `device`, `ad_network_type`, and `conversion_action_name`

### Charts & Visualization
- `google_ads_render_chart` — **MCP App. ALWAYS use this when the user asks for any chart, graph, map, or visualization.** Do NOT substitute a table or text summary. Supports 6 types: `bar` (compare values across campaigns/placements), `scatter` (correlation between two metrics), `timeseries` (metrics over time), `funnel` (conversion stages), `waterfall` (cumulative contribution), `choropleth` (US state heatmap). Fetch the data first with insights or performance report tools, then pass the structured data here. This renders an interactive visual — it is the correct tool whenever a chart is explicitly requested.

### Conversion Actions
- `google_ads_get_conversion_actions` — List conversion actions by status — foundational for understanding what conversions are tracked before interpreting ROAS or conversion metrics. Reports configuration and recent firing volume only; it carries no conversion *value*. For per-conversion-action performance (counts plus value, filterable by campaign and date range), use `google_ads_get_performance_report` and read its `conversion_breakdown` field.

> **Guidance:** Before analyzing conversion metrics or ROAS for any account, call `google_ads_get_conversion_actions` to establish which conversion actions are active and which are included in the aggregate "Conversions" metric.

### Recommendations
- `google_ads_get_auto_applied_recommendations` — Check which recommendation types Google is auto-applying to an account. Critical for understanding automated changes to campaigns (e.g., auto-adjusted bids, expanded keywords).

### Keywords
- `google_ads_list_keywords` — Keywords with their policy status: `approval_status` (APPROVED, DISAPPROVED, PENDING_REVIEW, UNDER_REVIEW), `disapproval_reasons` in Google's own wording, `system_serving_status` (ELIGIBLE, or RARELY_SERVED for low search volume), `final_urls`, and the campaign and ad group ids, names and statuses. Filters: `campaign_id`, `ad_group_id`, `status` (default ENABLED and PAUSED), `approval_status`, `system_serving_status`, `match_type`. Always live, never cached; paginated with `nextCursor`. Negative keywords are not listed (use `google_ads_list_negative_keywords`). **Route "which keywords are disapproved, under review or rarely served, and why" here.**
- `google_ads_get_keyword_performance` — Keyword metrics with quality scores, match type filtering, and ordering. Only keywords that served appear, so it never shows a disapproved keyword; for policy status use `google_ads_list_keywords`.
- `google_ads_get_search_terms_report` — Search terms report with status filtering and ordering. The default rows come from `search_term_view` and **never include Performance Max campaigns**. Set `include_pmax_search_terms: true` for each individual query a PMax campaign showed on (`campaign_search_term_view`): one row per campaign and query, with no ad group, carrying impressions, clicks, cost and conversions. It works account-wide or with `campaign_id`. `search_term_status: ["NONE", "ADDED"]` leaves out queries already negated (EXCLUDED, ADDED_EXCLUDED), and `include_conversion_breakdown: true` adds per-conversion-action conversions keyed by query text. The response's `coverage` block compares the totals of every matching query (all pages) with the PMax campaigns' own totals on the Search network and on all networks: report it as a share of spend, never as all of PMax spend. `ad_group_id`, `include_landing_pages`, `pmax_search_categories` and keyword segments are refused with a 422 in this mode. `pmax_search_categories: true` is a separate mode that returns grouped search categories (themes), not queries. **Route "which queries did my Performance Max campaign show on", "PMax queries to negate" and "which PMax queries converted" to `include_pmax_search_terms`, and "PMax search categories or themes" to `pmax_search_categories`.**

### Negative Keywords
- `google_ads_list_negative_keywords` — List negative keywords at campaign or ad-group level. Filter by match type or scope to a specific campaign/ad group. Essential for search term audit workflows — cross-reference with `google_ads_get_search_terms_report` to find wasteful queries that should be negated.
- `google_ads_list_negative_keyword_lists` — List shared negative keyword lists and their associated campaigns. Use to audit shared exclusion lists across campaigns.

### Keyword Planning
- `google_ads_generate_keyword_ideas` — Keyword suggestions from seed `keywords` and/or a `url`, with average monthly searches, competition and bid ranges; `include_monthly_volumes: true` adds seasonal trends. Near-identical keywords can come back as one row, which names the others in `close_variants`
- `google_ads_get_keyword_historical_metrics` — Search volume, competition and bid estimates for keywords you already have (1–200). Near-identical keywords can share one row, so look for each in `text` and `close_variants`
- `google_ads_generate_keyword_forecast_metrics` — Projected cost for a keyword set at a given `daily_budget_micros` and `bidding_strategy`, plus clicks and average CPC (MANUAL_CPC, MAXIMIZE_CLICKS) or conversions and CPA (MAXIMIZE_CONVERSIONS). Google's forecast has no impressions or CTR
- `google_ads_generate_ad_group_themes` — Suggests which existing ad group each keyword belongs in, with recommended match types

### Landing Pages
- `google_ads_get_landing_page_report` — Clicks, impressions, cost, conversions (with a per-conversion-action breakdown) and `speed_score` for each landing page URL. `speed_score` is Google's mobile landing page speed score, 1–10 with 10 fastest, measured from mobile ad clicks; `null` means Google has no measurement for that row (common with little mobile traffic), not that the page is slow. It is the only landing page quality signal Google Ads still reports. Filter with `url_contains`, `campaign_id` or `ad_group_id`; segment by `date`, `device` or `ad_network_type`; paginated with `nextCursor`. **Preferred tool for any landing page question; do not use `google_ads_get_insights` or `google_ads_list_ads` for landing page data.**

### Shopping and Merchant Center
- `google_ads_get_shopping_product_status` — Which advertised Shopping products cannot serve or serve limited, and why: each product's `status` (`NOT_ELIGIBLE`, `ELIGIBLE_LIMITED`, `ELIGIBLE`), its issues and its metrics for the period, plus a `summary` counting the whole scope by status, issue and region. Default scope: `NOT_ELIGIBLE` and `ELIGIBLE_LIMITED` products in the merchants and feed labels that the account's enabled campaigns advertise from a Merchant Center feed (Shopping, Performance Max, Demand Gen or any other type). `campaign_id` narrows to one campaign, with that campaign's own status (a product its listing groups exclude shows here); `item_ids` looks up specific products at any status; `statuses` can add `"ELIGIBLE"`; `include_warnings: true` adds eligible products that carry an issue. Read live from Google, never cached; paginated with `nextCursor`. **Route "is this product blocked from my Shopping or Performance Max ads" here.**
- `google_ads_get_shopping_product_report` — What each product earns and spends in campaigns that use a Merchant Center feed: impressions, clicks, cost, conversions, conversion value and ROAS per product, with its serving `status` and `issue_codes` next to them. Ranked by `order_by` (default `conversions_value`; `cost` finds the products that spend most). Narrow with `campaign_id` or `item_ids`; `segments: ["date"]` gives one row per product per day and needs one of them. Carries a `coverage` block (see Shopping Checks below). Read live from Google, never cached; paginated with `nextCursor`.
- `google_ads_list_merchant_center_accounts` — The Merchant Center accounts the Google connection can reach: `merchant_id` (the same number `google_ads_list_campaigns` shows), name, type and website. An advanced account holds no products itself: use one of its sub-accounts.
- `google_ads_get_merchant_center_status` — Merchant Center account health: account warnings and suspensions (a suspension shows as `CRITICAL`), and disapproval counts per destination and country, with the reasons. Pass `merchant_id`, or `customer_id` to find the Merchant Center account through that Google Ads account.
- `google_ads_list_merchant_center_products` — The price and sale price Google accepted for each product, whether a sale is live now, and each product's issues. Pass `feed_label` or `country` when the question is about one market: a whole catalog can be tens of thousands of rows. The first call on an account can answer `status: "building"`; call again in about a minute.

The three Merchant Center tools never change Merchant Center, and they need Merchant Center access on the Google connection, which is off by default. If one says the access is off, tell the user to click **Turn on Merchant Center** on that Google connection in Hopkin's Connections page, then retry. `google_ads_list_connections` shows which connections have it on (`merchant_center_access`). The two Shopping product tools read through Google Ads and work without it.

### URL Tracking
- `google_ads_get_url_tracking_config` — **Preferred tool for any UTM or tracking audit.** Tracking template, final URL suffix, custom parameters and final URLs at every level (account, campaign, ad group, ad, keyword, asset, Performance Max asset group) in one call, plus the effective value resolved through Google's precedence chain and the level that set it. `scope: "overrides"` returns only entities that set their own values. Do not chain list tools for this

### Assets
- `google_ads_get_asset_report` — Asset-level performance report across AD_GROUP, CAMPAIGN, CUSTOMER, and ASSET_GROUP hierarchy levels. Returns per-asset metrics, performance labels, optional conversion breakdowns, and optional change history.

### Creative
- `google_ads_preview_ads` — **MCP App.** Renders ads with their creative (images, YouTube thumbnails) and a configurable metrics overlay. Offer it when the user asks what their ads look like or is comparing creative. Takes up to 20 ads with optional per-ad metric values

### Activity
- `google_ads_get_activities` — Change history (audit log) for an account. Shows what changed, when, and by whom. Filter by resource type or specific `asset_ids` (automatically sets resource_type to ASSET).

### Visualization
- `google_ads_render_chart` — **MCP App.** Renders interactive data visualization charts. Supports bar, scatter, timeseries, funnel, waterfall, and choropleth chart types. Use after fetching data with analytics tools to present visual reports. Always render charts when presenting performance trends, campaign comparisons, or geographic data — do not substitute a table or text summary when a chart is requested.

### Connections

Tools accept an optional `connection_id`. `google_ads_list_connections` lists them; call `google_ads_set_default_connection` only when the user asks.

### Feedback
- `google_ads_developer_feedback` — Submit feature requests and workflow gap reports

## Core Capabilities

This skill supports ten primary report types and a developer feedback workflow for write operations.

### Report Types

1. **Geographic Performance Reports** — Location-based performance by country, city, region, metro, or other geo levels
2. **Campaign Performance Reports** — Overall campaign metrics, spending, ROAS, and performance analysis, plus campaign settings (networks, AI Max, final URL expansion, ad schedules)
3. **Keyword Analysis Reports** — Keyword performance, quality scores, search terms, policy (approval) status, and optimization opportunities
4. **Ad Performance Reports** — Individual ad performance, RSA analysis, and creative effectiveness
5. **Budget & Spend Reports** — Budget tracking, spend pacing, cost analysis, and forecasting
6. **Asset Reports** — Per-asset metrics across hierarchy levels (AD_GROUP, CAMPAIGN, CUSTOMER, PMax) with performance labels and optional conversion breakdowns
7. **Negative Keyword Audit** — Review negative keywords across campaigns and shared lists, cross-reference with search terms to identify gaps
8. **Auto-Applied Recommendations Audit** — Review which recommendation types Google is automatically applying to the account
9. **Landing Page Reports** — Per-URL clicks, cost, conversions and mobile speed score; find slow or non-converting pages
10. **Shopping Checks** — Which Shopping products cannot serve and why, what each product earns and spends, and Merchant Center account health and prices

### Data Visualization

After fetching report data, proactively render charts to make insights more accessible. Use `google_ads_render_chart` to visualize data — always pair charts with a summary table and textual insights.

**When to use each chart type:**
- **Campaign/entity comparisons** → bar chart (spend, ROAS, conversions by campaign)
- **Trends over time** → timeseries chart (daily/weekly spend, CTR, conversions)
- **Conversion funnel** → funnel chart (impressions → clicks → conversions → purchases)
- **Metric correlations** → scatter chart (spend vs ROAS, CPC vs CTR)
- **Budget breakdown** → waterfall chart (spend by campaign with CPA coloring)
- **Geographic performance** → choropleth chart (US state-level spend or conversions)

Charts enhance the report — they don't replace the analysis. Always include written insights alongside visualizations.

### Write Operations (Unsupported — Developer Feedback)

The Hopkin Google Ads MCP does not change your Google Ads account. Its only write tools act on Hopkin's own records or send feedback: connection management (`google_ads_rename_connection`, `google_ads_set_default_connection`, `google_ads_share_connection`, `google_ads_unshare_connection`, `google_ads_revoke_connection`) `google_ads_developer_feedback`, which sends your feedback to Hopkin, and `google_ads_get_billing_status`, which can create a Stripe checkout link when the organization owner asks to pay. When a user requests write operations in the account (create campaign, update budget, pause ads, etc.):

1. **Inform the user** that write operations are not yet available via Hopkin
2. **Offer to send a feature request** to Hopkin with `google_ads_developer_feedback`, and call it only if the user says yes, with:
   - `feedback_type: "workflow_gap"`
   - `title`: Description of the write operation requested
   - `description`: What the user was trying to do
   - `current_workaround`: How you worked around the limitation (if applicable)
   - `priority`: Based on user's urgency
3. **Provide guidance** on performing the action manually via Google Ads

### Feedback to Hopkin

`google_ads_developer_feedback` sends a short description of a missing capability or fault to Hopkin. Call it only when the user asks you to report something, or after you have asked the user whether to send it and they said yes. Never call it automatically or on your own initiative, and keep the description to the gap or fault itself: do not include the conversation, its history or a summary of it.

## Report Workflows

### Geographic Performance Report

Analyze campaign performance across geographic locations — countries, cities, regions, metros, and more. Identify top-performing geographies, underperforming regions, and geo-targeting opportunities.

**Primary tool:** `google_ads_get_geo_performance` — dedicated tool for geographic data using the `geographic_view` resource with automatic geo name resolution

**See detailed workflow:** **references/workflows/geo-performance.md**

---

### Campaign Performance Report

Analyze overall campaign performance, compare campaigns across an account, identify top and bottom performers, understand ROAS and conversion metrics, and evaluate campaign effectiveness.

**Primary tool:** `google_ads_get_performance_report` with `level: "CAMPAIGN"` — provides full-funnel metrics plus per-conversion-action breakdowns in a single call

**See detailed workflow:** **references/workflows/campaign-performance.md**

---

### Campaign Settings Audit

Answer "is this campaign on search partners or the Display Network", "is AI Max or final URL expansion on", "when does it run" and "did a campaign setting change".

**Primary tool:** `google_ads_list_campaigns` — every row carries the current `networkSettings`, `aiMax`, `assetAutomation` and `finalUrlExpansion`, whatever `include_criteria` is. For ad schedules, use the default `include_criteria` (`"summary"`) or `"full"`, never `"none"`, which omits `adSchedules`, so a schedule read from a `"none"` call is not fetched rather than "runs at all hours". A `null` setting is never "off". Pair it with `google_ads_get_activities` (`resource_type: "CAMPAIGN"`) for the date and author of a change.

---

### Keyword Analysis Report

Evaluate keyword performance, analyze search terms, understand quality scores, identify negative keyword opportunities, and optimize keyword bidding strategies.

**Primary tools:** `google_ads_get_keyword_performance` + `google_ads_get_search_terms_report`; `google_ads_list_keywords` for policy status

**Note:** The keyword analysis workflow supports cross-referencing with `google_ads_list_negative_keywords` to identify search terms that should be negated. After pulling search terms, compare against existing negative keywords to find gaps in your exclusion strategy.

**Policy status:** For "which keywords are disapproved or under review" or "why is this keyword not serving", use `google_ads_list_keywords` with `approval_status` set to `["DISAPPROVED", "UNDER_REVIEW", "PENDING_REVIEW"]`, or `system_serving_status` set to `["RARELY_SERVED"]`. Each row carries `disapproval_reasons`. Performance reports only contain keywords that served, so they cannot answer this.

**Performance Max search terms:** PMax campaigns are absent from the default search terms rows. For "which queries did my PMax campaigns show on", "PMax queries I haven't negated yet" or "which PMax queries converted, and on which conversion action", call `google_ads_get_search_terms_report` with `include_pmax_search_terms: true` (account-wide or with `campaign_id`), `search_term_status: ["NONE", "ADDED"]` to skip queries already negated, `order_by` `"cost"` (waste) or `"conversions"` (winners), and `include_conversion_breakdown: true` when the conversion action matters. Leave out `ad_group_id` and `include_landing_pages`: PMax has no ad groups, the tool refuses them with a 422, and the fix is to call again without them and tell the user per-ad-group landing pages do not exist for PMax queries. Use `pmax_search_categories` only when the user wants grouped themes, never as a stand-in for individual queries. State the `coverage` block in the answer: the visible queries' cost as a share of the campaigns' Search network cost and all-networks cost. The rest is spend outside Search plus queries Google does not disclose.

**See detailed workflow:** **references/workflows/keyword-analysis.md**

---

### Ad Performance Report

Examine individual ad effectiveness, analyze RSA (Responsive Search Ad) asset performance, identify best-performing ad copy, and understand creative impact on conversions.

**Primary tools:** `google_ads_list_ads` + `google_ads_get_insights` with `level: "AD"`

**See detailed workflow:** **references/workflows/ad-performance.md**

---

### Budget & Spend Report

Monitor budget utilization and spending patterns, forecast end-of-period spend, identify budget-constrained campaigns, analyze cost efficiency, and ensure optimal budget allocation.

**Primary tools:** `google_ads_list_campaigns` for budgets + `google_ads_get_insights` with `segments: ["date"]` for daily trends

**See detailed workflow:** **references/workflows/budget-spend.md**

---

### Asset Report

Analyze individual asset performance across all hierarchy levels — including RSA headline/description performance labels, PMax asset group assets, and account-wide assets. Identify top-performing creative assets, underperformers, and assets with policy issues.

**Primary tool:** `google_ads_get_asset_report` — multi-level asset performance with optional conversion breakdowns and change history

**Key parameters:**
- `levels` — Limit to specific levels (e.g., `["AD_GROUP"]` for RSA assets, `["CAMPAIGN"]` for PMax)
- `field_types` — Filter by creative type (e.g., `["HEADLINE", "DESCRIPTION"]` for RSA text assets)
- `order_by` — Sort by `impressions`, `clicks`, `cost`, `conversions`, or `ctr`
- `include_change_history: true` — Adds `added_at`/`last_modified_at` to each asset row
- `include_conversion_breakdown: true` — Adds per-conversion-action breakdown (increases response size)

**Common use cases:**
- RSA headline/description performance: `levels: ["AD_GROUP"]`, `field_types: ["HEADLINE", "DESCRIPTION"]`
- PMax creative analysis: `levels: ["CAMPAIGN"]` (automatically includes ASSET_GROUP queries)
- Top assets by spend: `order_by: "cost"`, `limit: 50`
- Audit asset change history: `include_change_history: true`

**See detailed workflow:** **references/workflows/asset-report.md**

---

### Landing Page Report

Rank landing pages by clicks, cost, conversions and mobile speed, and find slow or non-converting pages.

**Primary tool:** `google_ads_get_landing_page_report` — narrow with `url_contains` or `campaign_id`; add `segments: ["date"]` for a daily trend. Report `speed_score` as returned (1–10) and say "not measured" for `null`, never "slow".

---

### Shopping Checks

Answer "which of my products are not serving, and why", "which products drive or waste spend" and "is my Merchant Center account healthy". Use the three Google Ads tools together:

1. **Find the campaign's feed.** `google_ads_list_campaigns`: Shopping and retail Performance Max rows carry `merchant_id`, `feed_label` and `campaign_priority`. A row without them has no product feed.
2. **Check product status for that campaign.** `google_ads_get_shopping_product_status` with `campaign_id`, so statuses are the campaign's own. Without `campaign_id` it covers every feed the account's enabled campaigns advertise. Read `summary.by_issue` for the most common causes.
3. **Read the product report.** `google_ads_get_shopping_product_report` with the same `campaign_id`: each product's spend and return sit next to its `status` and `issue_codes`, so a top seller that is now `NOT_ELIGIBLE`, or a big spender that is `ELIGIBLE_LIMITED`, stands out. The report's `item_id` is lowercase; `item_ids` on the status tool matches it case-insensitively.

**"No Merchant Center link" is not "the catalog is empty".** Both Shopping tools return `merchant_center_link`. Read it before saying there are no products:
- `"none"`: the Google Ads account has no Merchant Center link, so Google Ads has no products for it. Say that, and pass on the note on how to link one.
- `"unknown"`: the account has only links of an unknown type. If no products come back, ask the user to check the Merchant Center link in Google Ads.
- `"linked"` and no rows: read the `note`. Either no enabled campaign advertises from a feed, or the chosen campaign has no feed. With the default statuses, an empty status result with no note means no advertised product has a problem.

If the link check itself fails, the report leaves `merchant_center_link` out and says so in `warnings`.

**Performance Max reports per-product data for only part of its spend.** Performance Max and Demand Gen traffic that did not come from product ads has no product row. The report's `coverage` block compares `coverage.products` (every product row across all pages, plus unattributed clicks) with `coverage.campaigns` (the feed campaigns' own totals). Read it before drawing a conclusion, and state the share in the answer, for example "product rows cover N% of this campaign's cost". Compare clicks, cost and conversion value, not impressions: Google counts an impression for each product shown, so product impressions can exceed campaign impressions. Never present product totals as the campaign total. `coverage.campaigns` is left out when `item_ids` is passed.

**Merchant Center questions** (these need Merchant Center access on the connection; see the tools above):
- **Account health:** `google_ads_get_merchant_center_status` for account warnings and suspensions, and for disapproval counts per destination and country.
- **Prices:** `google_ads_list_merchant_center_products` for the price and sale price Google accepted, and for each product's issues. Pass `feed_label` or `country` when the question is about one market.
- **Ads blocking:** `google_ads_get_shopping_product_status` for "is this product blocked from my Shopping or Performance Max ads".

---

### Client-Side Tracking Audit (Browser)

When the numbers point at a tracking problem rather than a media problem, audit the site itself. The **Hopkin Tag Inspector** Chrome extension reports every analytics and ad tag that fired, per-vendor event counts, findings, and the conversions that were expected but never fired. On Google Ads this catches conversion tags that fire twice on one page, and conversions sent without `value` and `currency` — both quietly distort Smart Bidding while `google_ads_get_conversion_actions` still reports the action as healthy.

This runs in the browser, not on the MCP server: it needs browser control, and Hopkin's servers cannot observe client-side tag behavior on their own.

**Step 1 — is the extension there?** Run this in the page:

```js
typeof window.__hopkinTagInspector
```

**If `"object"` — one call does it.** The session is already recording (every capturable page starts one on navigation):

```js
await window.__hopkinTagInspector.getAudit()
```

Returns `events.total`, `vendors[]` (`vendor`, `eventCount`, `droppedCount`), `findings[]` (`severity`, `ruleId`), `coverage.missing` — the conversions expected and never fired, which is the highest-value field — and `redacted`. Also available: `status()`, `startRecording({ reset })`, `queryEvents({ vendor, eventName, limit })`. There is deliberately no `stopRecording`, and redaction cannot be disabled from the page.

If it returns `undefined`, **reload once and re-probe** — the API is absent until a reload after install. Still `undefined` means: not installed, this origin not granted, or a page Chrome refuses to let extensions script. Say which.

**If not installed:** https://chromewebstore.google.com/detail/hopkin-tag-inspector/ahgjbbnglgnladgimapeecjmhlhmacgg — free, no account. Send the user that link; retrying will not fix it.

**Fuller playbook** — safety rules, operational traps, and three canned probes for auditing *without* the extension (inventory, config diff, safe conversion replay): read the MCP resource `hopkin://tag-inspector/tracking-audit`, or if you cannot read MCP resources, fetch https://www.hopkin.ai/tag-inspector. Prefer it when you can reach it; the summary above is enough to start.

---

## Workflow Process

1. **Account Selection**: If no customer ID provided, use `google_ads_list_accounts` first and ask user which account to analyze
2. **Date Range**: Default to last 30 days if not specified
3. **Report Type Selection**: Determine which report type matches user intent
4. **Report Generation**: Use the appropriate Hopkin MCP tool
5. **Output Formatting**: Present data in clear tables with insights and actionable recommendations

## Best Practices

### Date Range Considerations

- **Short-term (1-7 days):** Recent changes, daily monitoring, quick checks
- **Medium-term (7-30 days):** Standard for performance evaluation, trend analysis
- **Long-term (30-90+ days):** Seasonal patterns, lifecycle analysis, strategic planning
- Account for conversion attribution delays (up to 7-30 days for some conversion types)

### Metric Selection Guidelines

Choose metrics appropriate to campaign goal:
- **Brand Awareness:** Impressions, reach, impression share, CPM
- **Traffic:** Clicks, CTR, CPC
- **Conversions:** Conversions, conversion value, ROAS, cost per conversion, conversion rate
- **Keywords:** Quality score, search impression share, top-of-page rate

### Geographic Analysis Best Practices

- **Use the dedicated tool:** Geographic segments (`geo_target_city`, `geo_target_region`, etc.) are only available on the `geographic_view` resource. Always use `google_ads_get_geo_performance` — never attempt geographic breakdowns via `google_ads_get_insights`.
- **One geo level per query:** Combining multiple geo levels (e.g., country + city) in a single query causes silent data loss in the Google Ads API. Run separate queries for each geo level.
- **Mind the location type:** Results include both `LOCATION_OF_PRESENCE` (user physically there) and `AREA_OF_INTEREST` (user searching about the location). Distinguish between these when making targeting recommendations — physical presence is more reliable for local businesses.
- **Use campaign filters for granularity:** At city/metro level, data can be sparse. Filter to a specific `campaign_id` to reduce noise and focus the analysis.
- **Limit appropriately:** Sub-country geo levels can return many rows. Use the `limit` parameter (up to 200) and note that results are ordered by cost descending by default, surfacing the highest-spend locations first.

### Customer ID Formatting

**CRITICAL:** Google Ads customer IDs must be without hyphens:
- **Correct:** `1234567890`
- **Incorrect:** `123-456-7890`

When users provide customer IDs with hyphens, remove them before making API calls.

### Report Formatting Preferences

- Use tables for multi-row data with consistent columns
- Use currency symbols for monetary values (e.g., $1,234.56)
- Use percentage format for rates (e.g., 2.45% CTR)
- Use thousands separators for large numbers (e.g., 1,234,567)
- Round appropriately: currency to 2 decimals, percentages to 2 decimals, counts to integers
- Sort meaningfully by cost, ROAS, conversions, or most relevant metric
- Include totals, averages, and report metadata (date range, customer ID, timestamp)

### Error Handling Patterns

When errors occur:

1. **Check authentication** — Run `google_ads_check_auth_status`; if not authenticated, direct the user to connect their account at https://app.hopkin.ai/?utm_source=claude-plugin&utm_medium=skill&utm_content=google-ads
2. **Validate inputs** — Ensure customer ID is 10 digits with no hyphens
3. **Inspect error messages** — Hopkin errors include specific guidance
4. **Retry with adjusted parameters** — Try shorter date ranges or simpler queries
5. **Consult troubleshooting guide** — See references/troubleshooting.md

---

## Troubleshooting

For detailed troubleshooting guidance, see **references/troubleshooting.md**.

Common quick fixes:

- **"MCP server not found"** — Verify Hopkin MCP configuration and token
- **"Not authenticated"** — Run `google_ads_check_auth_status`; direct user to connect their account at https://app.hopkin.ai/?utm_source=claude-plugin&utm_medium=skill&utm_content=google-ads
- **"Invalid customer ID"** — Remove hyphens from customer ID (use 1234567890, not 123-456-7890)
- **"Account not found"** — Verify customer ID and account access
- **"No data available"** — Check date range and campaign activity during period

---

## Additional Resources

For more detailed information:

- **references/troubleshooting.md** — Comprehensive error solutions and debugging steps
- **references/workflows/campaign-performance.md** — Detailed campaign performance report workflow
- **references/workflows/geo-performance.md** — Detailed geographic performance report workflow
- **references/workflows/keyword-analysis.md** — Detailed keyword analysis report workflow
- **references/workflows/ad-performance.md** — Detailed ad performance report workflow
- **references/workflows/budget-spend.md** — Detailed budget & spend report workflow
- **references/workflows/asset-report.md** — Detailed asset report workflow
- **Negative keyword audit workflow** — Use `google_ads_list_negative_keywords` and `google_ads_list_negative_keyword_lists` alongside `google_ads_get_search_terms_report` to identify search term exclusion gaps

---

**Requires:** Hopkin Google Ads MCP (https://app.hopkin.ai/?utm_source=claude-plugin&utm_medium=skill&utm_content=google-ads)
