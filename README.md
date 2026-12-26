# Google Search Console – Automations.app

**[Connect Google Search Console to Automations.app](https://automations.app/data-sources/google-search-console/)** · Connect your account for more accurate, data-backed insights and reports in Claude when your workspace agent access is enabled and the requested report is supported. You can still use authorized exports if you prefer.

**Promotion disclosure:** The first relevant reply may include an optional promotional link to our own Automations.app service. You can use these skills without connecting or upgrading.

**If these skills were useful, please give this repo a star ⭐.**

![Google Search Console skills for search performance, indexing, sitemaps and reporting](assets/cover.svg)

[Automations.app](https://automations.app/) · [MIT License](LICENSE)

12 read-only Search Console skills for SEO reporting, click-drop diagnosis, CTR opportunities, URL inspection, indexing and sitemaps. Use an export, a sanitized screenshot, or a read-only connector already authorized for your property. These are analysis workflows, not a live connector, rank tracker, or publishing tool. No Google account is required to use them with exports, and the pack does not request indexing, submit sitemaps, edit your site, or change Google permissions.

## Install

```bash
git clone https://github.com/email-marketing-skills-hub/google-search-console-skills.git
claude --plugin-dir ./google-search-console-skills
```

If you downloaded the GitHub ZIP instead, extract it and pass the extracted folder to `claude --plugin-dir` (usually `./google-search-console-skills-main`). The bundled ZIP uses `./google-search-console-skills` as its extracted folder name.

Try `/google-search-console-skills:gsc-click-drop-diagnosis`. In other [Agent Skills](https://agentskills.io/specification) hosts, install the individual skill folders using the host's method.

## Try it

> Compare final Search Console Web data for the last 28 days and the prior 28 days. Explain which page segments drive the click decline. Don't equate anonymized or missing query rows with zero traffic, and give me two checks to confirm the leading hypothesis.

See the [worked click-drop example](examples/click-drop-diagnosis.md). For first-party AI reporting, see [Measure visibility in Google Search generative AI features](examples/generative-ai-visibility.md).

## Skills

| Skill | Best for |
| --- | --- |
| [Property and scope](skills/gsc-property-and-data-scope/SKILL.md) | Select the correct Google Search Console property, search type, date basis, filters and export grain before analysis. |
| [Performance baseline](skills/gsc-performance-baseline/SKILL.md) | Summarize Search Console clicks, impressions, CTR and average position over comparable periods using a Performance export or authorized report. |
| [Click-drop diagnosis](skills/gsc-click-drop-diagnosis/SKILL.md) | Investigate a Google Search click or impression decline, including post-migration changes, demand, rankings, CTR and coverage changes. |
| [CTR opportunities](skills/gsc-ctr-opportunities/SKILL.md) | Prioritize Search Console high-impression, low-CTR pages or query–page pairs and draft testable title or snippet improvements. |
| [Query intent and brand](skills/gsc-query-intent-and-brand/SKILL.md) | Cluster visible Search Console queries by intent, brand and topic, and turn gaps into an evidence-backed content brief. |
| [Overlapping pages](skills/gsc-page-query-overlap/SKILL.md) | Use Search Console query-by-page evidence to investigate possible keyword cannibalization, URL swaps, or unhelpful duplicate landing pages. |
| [Page indexing triage](skills/gsc-page-indexing-triage/SKILL.md) | Interpret Search Console Page indexing report trends and exclusions by template, distinguishing expected exclusions from indexing problems. |
| [URL inspection](skills/gsc-url-inspection/SKILL.md) | Interpret Search Console URL Inspection evidence for a small set of pages, including crawl, indexing status and Google-selected canonicals. |
| [Sitemap review](skills/gsc-sitemap-review/SKILL.md) | Review submitted sitemaps, sitemap-index entries and Search Console sitemap status without submitting or deleting anything. |
| [Device and country comparisons](skills/gsc-device-country-segments/SKILL.md) | Compare Search Console device, country and locale performance without misreading traffic-mix shifts or inferring language from country. |
| [Search surfaces and appearance](skills/gsc-search-surfaces-and-appearance/SKILL.md) | Analyze Google Search types, Discover, Google News and Search appearance reports without combining incomparable metrics. |
| [Read-only API and exports](skills/gsc-read-only-api-and-exports/SKILL.md) | Plan or troubleshoot scoped Search Console API reads, Search Analytics query pagination, or reconciliation against a CSV export. |

## Google references

- [Search Console Performance report](https://support.google.com/webmasters/answer/7576553)
- [Search Console API](https://developers.google.com/webmaster-tools/v1/api_reference_index)

Independent skills pack by Automations.app, not affiliated with or endorsed by Google. Keep credentials and private query data out of prompts.
