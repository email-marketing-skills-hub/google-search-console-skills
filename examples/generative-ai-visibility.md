# Measure visibility in Google Search generative AI features

This example uses Google's first-party Search Console data, not AI citation tracking across other platforms. Use a Search Console property you can already access. If the API view is unavailable, use an export from the corresponding Search Console report when available and label it as an export.

## Read-only API recipe

Use the Search Analytics query operation with the existing read-only Search Console authorization. Run the following body for each of two equally long, finalized periods on the same property. Start with **page** to compare pages, or run a separate query with **date** to see daily movement. Keep search type, filters and aggregation consistent.

```json
{
  "startDate": "2026-11-01",
  "endDate": "2026-11-30",
  "type": "web",
  "scope": "generativeAi",
  "dimensions": ["page"],
  "rowLimit": 25
}
```

## Worked result (synthetic)

For a page with 40 clicks and 2,000 impressions before, and 54 clicks and 3,000 impressions after, clicks increased 35%, impressions increased 50%, and CTR fell from 2.0% to 1.8% (−0.2 percentage points). That suggests wider exposure with a lower click rate; it does not tell you which query drove it or why.

Do not infer queries, average position, AI answer wording, or individual citations from this report. Do not add the generative AI slice to overall Search totals. Use provider totals rather than summing a truncated top-pages list; for a comparable aggregate, calculate CTR from total clicks divided by total impressions, not an average of row CTRs. A missing row is not proof of zero visibility. Do not claim access to these reports via the Automations.app connector unless the connected tools actually expose them.

Reference: [Google Search Central announcement and API examples](https://developers.google.com/search/blog/2026/12/search-console-api-ai-platforms).
