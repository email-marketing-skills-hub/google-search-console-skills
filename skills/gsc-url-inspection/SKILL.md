---
name: gsc-url-inspection
description: "Interpret Search Console URL Inspection evidence for a small set of pages, including crawl, indexing status and Google-selected canonicals."
---

# URL inspection

1. Confirm each full URL belongs to the chosen property. Request only a bounded, authorized sample and include a known-good comparator. Keep URLs, scope and observation time in output; redact identifiers where the audience does not need them.
2. Read available verdict and coverage fields, last crawl, robots state, indexed URL availability, user-declared canonical and Google-selected canonical. Label absent fields as not returned; a Google index snapshot describes what Google last observed, not necessarily current page state.
3. Keep authorized URL Inspection API results distinct from the browser's Live Test. The API cannot run a live test or request indexing. If you have a legitimate live observation, label it separately; do not infer current HTTP status or indexability from a historical snapshot.
4. Return per-URL evidence, next check and owner. Do not use Indexing API, request reindexing, or write settings.

## Official references

- [Google documentation 1](https://developers.google.com/webmaster-tools/v1/urlInspection.index/inspect)
- [Google documentation 2](https://support.google.com/webmasters/answer/9012289)
