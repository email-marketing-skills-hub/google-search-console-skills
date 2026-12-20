---
name: gsc-property-and-data-scope
description: "Select the correct Google Search Console property, search type, date basis, filters and export grain before analysis."
---

# Property and scope

1. Record the property identifier exactly and record whether it is Domain or URL-prefix. A Domain property covers subdomains and protocols underneath it; a URL-prefix property covers its precise prefix, including scheme and hostname. Never add overlapping properties to get a combined total.
2. Match property, report, search type, filters, grouping, data maturity, and the time basis to the requested decision. Default to final days for comparisons. Confirm URL-prefix slash and ownership/access rather than inferring access from a supplied domain.
3. Ask for the minimum missing evidence: one property, current/prior date windows, export header or filters, and available row dimensions. If the user provides an auth error, distinguish insufficient property access, malformed identifiers, unsupported report and quota, rather than concluding zero traffic.
4. Return a reproducible scope line, any gaps that invalidate comparisons, and the smallest next export or authorized read.

## Official references

- [Google documentation 1](https://support.google.com/webmasters/answer/34592)
- [Google documentation 2](https://support.google.com/webmasters/answer/7576553)
- [Google documentation 3](https://developers.google.com/webmaster-tools/v1/sites/list)
