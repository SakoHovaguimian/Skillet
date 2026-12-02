# Metadata and measurement

## Match private data to the live listing

- Use authorized read access or a supplied export. Inspect the app ID, platform, version or status, locale, and export date. App information contains shared localized fields such as name and subtitle. Version information contains platform-specific fields such as keywords. A draft or newer release directory can differ from the live version. Compare the relevant version and treat a missing export key as unknown until the source confirms the field is empty.
- For keywords, compare the actual localized keyword field with the same locale's title and subtitle and with supported customer language. Look for redundant terms, malformed separators, or poor fit with the product. Respect word boundaries and punctuation in the language under review. Identical translations, inflection, or shared brand vocabulary may be deliberate. Use tracked rankings or search volume only if supplied or available through an authorized source. Record the provider, market, dates, and tracked terms. Ranking data describes search visibility for those terms. The private keyword list is a different artifact.
- For conversion, record the data source, metric definition, date range, denominators, filters, and any missing dimensions. Match storefront, platform, product page, and traffic source when the report supports them. Separate mixed-market or mixed-page baselines from a targeted comparison. Record whether the analytics can isolate the affected localization. Investigate source mix and available traffic before assigning a funnel problem to the listing.

Metadata workflow source. [Rork's localized metadata audit](https://github.com/rorkai/app-store-connect-cli-skills/blob/main/skills/asc-aso-audit/SKILL.md).

## Validate the exact localized string

Check Apple's current reference for the proposed field. Count each final localized string as written, including spaces, punctuation, and keyword separators.

| Field | Apple reference limit |
| --- | --- |
| App name | 2–30 characters |
| Subtitle | 30 characters |
| Keywords | 100 bytes for the entire field |
| Promotional text | 170 characters |
| Description | 4,000 characters |
| What's New | 4,000 characters |

For keywords, count the exact comma-delimited string as UTF-8 bytes, including commas. Preserve spaces inside meaningful phrases. Check Apple's field-specific keyword rules and avoid using other app or company names. For character-limited fields, report the count against the applicable limit. If the string uses composed characters, emoji, or other sequences whose counts differ across tools, verify how App Store Connect counts them when a read-only check is available. Otherwise flag uncertainty near the boundary and leave a margin. Keep locale-specific meaning and natural phrasing ahead of filling the available space.

Use the field-specific reference as the authority on limits. [App and compliance information](https://developer.apple.com/help/app-store-connect/reference/app-information/app-and-compliance-information/), [Platform version information](https://developer.apple.com/help/app-store-connect/reference/app-information/platform-version-information/).

## Design the measurement for the proposed change

| Proposed change | Primary metric and comparison |
| --- | --- |
| Screenshot replacement on a page eligible for Product Page Optimization | Use Apple's treatment conversion rate and estimated lift against the original. Brief one treatment changing only the proposed slot. Scope to the relevant localization where supported, record actual coverage, and use the reported confidence and sample size to interpret the result. |
| Screenshot replacement on a page without an eligible test | Compare the same listing or page segment before and after using the same available conversion metric. Match date-window length and weekdays, and account for changes in source mix, campaigns, pricing, and releases. Report the result as observational. |
| Title, subtitle, or keyword change aimed at discovery | Compare storefront-filtered unique impressions from App Store Search when available. State whether paid search traffic can be isolated. Use the same segments and matched windows and note release or campaign changes. If the aim is conversion, choose the relevant conversion metric and disclose the observational design. |

Product Page Optimization tests eligible assets such as screenshots. Check current eligibility for the app, page, and localization. Title, subtitle, and keyword text are outside the supported treatment fields. A plan can describe a test without creating it. [Product Page Optimization eligibility](https://developer.apple.com/help/app-store-connect/create-product-page-optimization-tests/overview-of-product-page-optimization/).

Use the definition from the actual Apple report or export. App Store Connect's general Conversion Rate is impression-based. Check the report's numerator and its treatment of pre-orders and redownloads. If using a separately calculated product-page rate, name the exact numerator and denominator and use matching page-attributed counts. Specify the baseline window and population and include counts or the minimum evidence needed to interpret the result. If the baseline is unavailable, say where to obtain it before the change. Use a measured lift or a supported directional result only after the comparison exists. Flag thin samples, mixed traffic, or overlapping releases when they weaken the conclusion. [App Analytics](https://developer.apple.com/app-store-connect/analytics/), [Analytics acquisition metrics](https://developer.apple.com/help/app-store-connect-analytics/acquisition/acquisition/).
