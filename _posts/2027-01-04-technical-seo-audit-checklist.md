---
layout: insight
slug: "technical-seo-audit-checklist"
title: "Technical SEO Audit Checklist for Multilingual Websites"
meta_title: "Technical SEO Audit Checklist for Multilingual Sites | Chrysaleon"
description: "A step-by-step technical SEO audit checklist for bilingual and multilingual websites: crawling, indexing, language URLs, hreflang, right-to-left templates, speed, structured data and reporting."
date: 2027-01-04
category: "Technical SEO"
read_time: "13 min read"
card_summary: "Crawling, indexing, language URLs, hreflang, right-to-left templates and Core Web Vitals: the technical checks every bilingual website needs."
excerpt_text: "Multilingual websites break in ways single-language sites never do: Arabic pages that never get indexed, language switchers that redirect Google away, templates that collapse in right-to-left. Here is a technical SEO audit checklist built for sites in English, Arabic and beyond."
banner_image: /assets/blog/technical-seo-audit-checklist/banner.jpg
cover: "/assets/blog/technical-seo-audit-checklist/cover.jpg"
cover_alt: "Technical SEO audit checklist"
key_points:
  - "Every language version needs its own crawlable, indexable URL"
  - "Automatic language redirects and cookie-based switching hide pages from Google"
  - "Hreflang, canonicals and sitemaps must agree with each other"
  - "Right-to-left templates need their own checks for layout, speed and structured data"
checklist:
  - "Every language version on its own URL, returning a 200 status"
  - "No automatic redirects based on browser language or location"
  - "Robots.txt and noindex tags checked for every language folder"
  - "Self-referencing canonicals on each language version"
  - "Hreflang with return links and an x-default"
  - "Separate XML sitemaps or sitemap entries for each language"
  - "Right-to-left templates tested on mobile"
  - "Core Web Vitals checked for both language templates"
  - "Structured data translated and valid on every version"
  - "Search Console reports reviewed by language and country"
faq:
  - question: "How often should a multilingual website be audited?"
    answer: "Run a full technical audit at least once a year, and a lighter check every month or after any major release. Multilingual sites need extra attention after template changes, because a fix in one language often breaks the other."
  - question: "Should Arabic pages use a subfolder, subdomain or separate domain?"
    answer: "Subfolders such as /ar/ are the simplest option for most brands, because the Arabic pages share the authority of the main domain. Separate country domains suit brands with distinct businesses and budgets in each country."
  - question: "Can Google index pages that switch language with JavaScript?"
    answer: "Google can render JavaScript, but content that changes language without changing the URL is hard to index reliably. Each language should have its own URL that loads the right content directly."
  - question: "Do I need hreflang if my site has only English and Arabic?"
    answer: "Hreflang helps even with two languages, because it tells Google which version to show to each searcher. It matters most when the two versions target the same countries or when Arabic pages are new and weakly linked."
  - question: "Which tools do I need for a technical SEO audit?"
    answer: "Google Search Console, a crawler such as Screaming Frog or Sitebulb, PageSpeed Insights and the Rich Results Test cover most checks. Large sites also benefit from server log analysis to see how Googlebot actually crawls each language."
cta_heading: "Want a technical audit of your bilingual website?"
cta_text: "Chrysaleon audits English and Arabic websites for crawling, indexing, hreflang, speed and structured data, then delivers a prioritised fix list your developer can act on. Fill out the contact form with your website to receive a first technical review within two working days."
cta_button: "Book a technical review"
related_service: "technical-on-page-seo"
related_articles:
  - "website-restructuring-seo-checklist"
  - "arabic-keyword-research"
  - "ai-search-visibility-luxury-brands"
---
A multilingual website doubles the number of things that can go wrong. Each language adds URLs, templates, metadata and signals that must agree with one another, and a mistake in one version can hide it from Google entirely. Bilingual sites in the Gulf face extra challenges too: right-to-left layouts, Arabic URLs and language switchers that often redirect visitors in ways search engines cannot follow. A structured audit backed by [technical and on-page SEO expertise](/services/technical-on-page-seo) finds those problems before they cost rankings.

## Before the audit: define scope and access

Start by listing every language and market the site serves, and every place those versions live: subfolders, subdomains or separate domains. Note which languages are complete and which are partial, because a half-translated section creates different issues from a fully localized one.

Gather access before crawling. You need Google Search Console for every property, analytics, the content management system, the hosting or CDN dashboard and, ideally, a developer contact. Server logs help on large sites, because they show which pages Googlebot actually requests in each language.

Agree the goals as well. An audit for a site preparing to launch in Saudi Arabia focuses on different checks from an audit for a site losing Arabic traffic after a redesign. Clear goals keep the findings practical.

Record a baseline before changing anything. Note indexed page counts, impressions and clicks for each language and country, Core Web Vitals status and the rankings of a few priority keywords in English and Arabic. A baseline turns the audit's results into evidence, and it shows quickly whether a later change helped or hurt.

## Crawling and access

Google's [Search Essentials](https://developers.google.com/search/docs/essentials){:target="_blank" rel="noopener"} set out the minimum technical requirements: Googlebot must be able to reach the page, the page must return a working status code, and the content must be indexable. Every language version needs to pass all three.

### Robots.txt

Check robots.txt for rules that block whole language folders, parameters used by language switchers or resources such as CSS and JavaScript that the Arabic templates need. Staging rules that block everything sometimes survive a launch, and partial rules sometimes block /ar/ by accident when developers copy patterns between environments.

### Status codes

Crawl every language version and confirm that indexable pages return a 200 status. Look for language pages that return 404 because a translation was never published, soft 404s that show an empty template, and redirect chains created when URLs changed in one language but not the other.

### Language switchers

Test how the switcher works. A good switcher links to the equivalent page in the other language with a normal HTML link. A poor one uses JavaScript without links, sets a cookie and reloads the same URL, or sends every visitor to the Arabic homepage instead of the matching page. Google crawls links, so switchers without real links leave language versions undiscovered.

### Automatic redirects

Avoid redirecting visitors based on browser language or IP location. Googlebot usually crawls from the United States without a language preference, so automatic redirects can stop it from ever seeing the Arabic version. Offer a clear switcher or a suggestion banner instead, and let users choose.

## Indexing

Open the page indexing report in Search Console and filter by language folder where possible. Compare the number of indexed pages with the number of pages that should be indexed in each language. A large gap in one language usually points to a technical cause.

Check meta robots tags and X-Robots-Tag headers on every template. Noindex tags copied from staging, or applied to translated templates during testing, are among the most common reasons Arabic pages never appear in search. Check also for pages marked as duplicates, crawled but not indexed, or discovered but not indexed, and review samples from each group.

Thin translations deserve attention. Pages with a translated menu and footer but untranslated main content may be treated as duplicates of the original. Google's guidance treats localized pages as duplicates only when the main content remains untranslated, so the fix is full translation or exclusion of those pages from indexing until they are ready.

![Technical audit stages for multilingual sites](/assets/blog/technical-seo-audit-checklist/image-1.jpg)

## URL structure for each language

Each language needs its own URL. Common structures include subfolders such as example.com/ar/, subdomains such as ar.example.com and separate country domains. Subfolders usually work best for brands managing one site, because all languages share the domain's authority and a single Search Console property.

Check consistency. The same page should follow the same pattern in every language, and URLs should not mix structures, for example some Arabic pages in /ar/ and others with a ?lang=ar parameter. Parameter-based language versions are harder to manage and easier to break.

Decide whether Arabic URLs use Arabic characters or Latin slugs. Both can work. Arabic slugs look natural to Arabic readers in search results, but they appear as long encoded strings when copied into emails and chats. Latin slugs are easier to share and maintain. Whatever the choice, keep it consistent across the site.

## Canonical tags

Each language version should carry a canonical tag pointing to itself. A frequent mistake sets the Arabic page's canonical to the English page, which tells Google to ignore the Arabic version and index only the English one. Check canonicals on every template, including paginated listings, filtered category pages and blog archives.

Canonicals must also agree with hreflang and sitemaps. When a page's canonical points one way, its hreflang another and the sitemap lists a third URL, Google has to guess, and it may guess wrong.

## Hreflang

Hreflang tells Google which language and region each version serves, so the right page appears for each searcher. Google's documentation on [localized versions](https://developers.google.com/search/docs/specialty/international/localized-versions){:target="_blank" rel="noopener"} explains the three ways to add it: HTML link elements, HTTP headers or XML sitemaps.

Audit the essentials. Each version must list itself and every other version, and every annotation must be returned by the page it points to. Language codes must follow ISO 639-1, such as ar and en, with optional ISO 3166-1 region codes such as SA or AE. Region-only codes are invalid, and invented codes are ignored. An x-default value should point to a language selector or the main fallback page.

Hreflang errors rarely cause penalties, but they cause the wrong version to rank: English pages showing to Arabic searchers in Riyadh, or Saudi pages appearing in UAE results. A detailed hreflang setup guide for Arabic and English sites will follow in this series.

## XML sitemaps

Confirm that every indexable page in every language appears in an XML sitemap, and that no redirected, noindexed or broken pages appear there. Many sites use separate sitemaps for each language, which makes indexing reports easier to read in Search Console.

If the site uses sitemap-based hreflang, check that every entry includes all its alternates and that the URLs match the canonical versions exactly, including trailing slashes and protocol. Submit each sitemap in Search Console and check the submitted and indexed counts regularly.

## Right-to-left templates

Arabic pages run right to left, and templates often break in subtle ways when the direction flips. Check that the html element carries the correct dir="rtl" and lang="ar" attributes, that navigation, breadcrumbs and pagination run in the right direction, and that icons such as arrows point the right way.

Mixed content needs care. Arabic text containing English brand names, numbers, prices and phone numbers can render in the wrong order if the template does not handle bidirectional text properly. Review key pages on real mobile devices, not only on desktop browsers, because most Gulf traffic arrives on phones.

Fonts matter for speed and readability. Arabic web fonts can be large, and loading several weights for both scripts slows the page. Subset fonts where possible, preload the main font and check that fallback fonts display Arabic clearly while custom fonts load.

## Page speed and Core Web Vitals

Core Web Vitals measure loading, responsiveness and visual stability. Google's [Web Vitals guidance](https://web.dev/articles/vitals){:target="_blank" rel="noopener"} sets good thresholds of 2.5 seconds for Largest Contentful Paint, 200 milliseconds for Interaction to Next Paint and 0.1 for Cumulative Layout Shift, measured at the 75th percentile of real visits.

Check both language templates separately in PageSpeed Insights and in the Core Web Vitals report in Search Console. Arabic templates often perform worse because of extra fonts, mirrored layout scripts or images that were never compressed. Gulf mobile networks are fast, but heavy pages still lose visitors on slower connections and older devices.

Common fixes include compressing and resizing images, lazy-loading images below the fold, reserving space for banners and embeds, removing unused scripts and serving assets from a CDN with locations near the Gulf.

## Internal linking between languages

Each language version should have its own complete internal linking: navigation, breadcrumbs, related links and in-content links that stay within the same language. Arabic pages that link mostly to English pages send confusing signals and leave Arabic sections weakly connected.

Check for orphan pages, which no other page links to, in each language. Newly translated pages often end up orphaned because menus and related-article modules were only built for the original language. Crawl data shows which pages receive few or no internal links.

The language switcher links between equivalents and should appear on every page. It complements hreflang and helps both users and crawlers move between versions.

## On-page elements in every language

Every page needs a unique title tag, meta description and main heading in its own language. Look for Arabic pages that still carry English titles, duplicate titles across many pages, and metadata translated word for word instead of written for Arabic search. Keyword research for each language should guide these elements, and the guide to [Arabic keyword research](/blog/arabic-keyword-research) explains how spelling variants and Gulf vocabulary shape them.

Check image alt text, Open Graph tags and social previews in each language as well. Arabic pages shared on WhatsApp or X with English previews look careless to Gulf readers and lose clicks.

![Audit checks by language version](/assets/blog/technical-seo-audit-checklist/image-2.jpg)

## Structured data

Structured data helps search engines understand businesses, services, products, articles and reviews. Each language version should carry structured data in its own language, with names, descriptions and addresses translated, and with URLs pointing to the same-language pages.

Test key templates in Google's Rich Results Test and the Schema Markup Validator. Common problems include English-only structured data on Arabic pages, prices without currency codes, and Organization or LocalBusiness data that differs between versions. Consistent entity data across languages also helps AI assistants describe the brand accurately, a topic covered in the article on [AI search visibility for luxury brands](/blog/ai-search-visibility-luxury-brands).

## Duplicate content, filters and pagination

Large multilingual sites often generate thousands of near-identical URLs through filters, sorting options, tracking parameters and internal search pages. Each language multiplies the problem. A property portal with filters for city, price and bedrooms in English and Arabic can produce more filter URLs than real listings, and Googlebot can spend its time crawling them instead of the pages that matter.

Review which filtered and parameter URLs are indexable. Keep valuable combinations, such as a popular city and property type, as clean indexable pages with their own content, and keep the rest out of the index with canonicals, noindex tags or by not linking to them at all. Make sure the same rules apply in every language, because developers often configure the English version carefully and leave the Arabic version open.

Pagination needs plain, crawlable links between pages in each language, with self-referencing canonicals on every page in the series. Pointing every paginated page's canonical to the first page hides the listings deeper in the series.

## Images and media in each language

Images often carry text: banners, infographics, product labels and promotional graphics. Arabic pages that reuse English images with English text look unfinished and miss a chance to rank in Arabic image search. Where text appears in an image, create an Arabic version, and write alt text in Arabic on Arabic pages.

Check file sizes and formats across both versions. Modern formats such as WebP or AVIF reduce weight considerably, and responsive image markup serves smaller files to phones. Videos embedded on Arabic pages should carry Arabic titles and descriptions, and transcripts or captions in Arabic help both users and search engines understand them.

## JavaScript and rendering

Many modern websites build content with JavaScript frameworks. Google can render JavaScript, but rendering takes resources and time, and content that only appears after user interaction may never be indexed. Check that main content, links and metadata appear in the rendered HTML for every language version.

Use the URL Inspection tool in Search Console to view the rendered page for sample URLs in each language. Compare it with what users see. Missing text, missing links or the wrong language in the rendered output point to rendering problems that need developer attention.

## Mobile usability

Most Gulf users browse on phones, so every template must work well on small screens in both directions. Check tap targets, font sizes, menus, forms and pop-ups on Arabic and English pages. Arabic text often needs slightly larger font sizes and more line height to stay readable on mobile.

Pop-ups and banners deserve a close look. Cookie notices, language suggestions and promotional overlays that cover the main content frustrate users and can hurt performance in search. Keep them small and easy to dismiss.

## Security and server checks

Confirm that every language version loads over HTTPS without mixed-content warnings, that HTTP versions redirect to HTTPS in one step, and that www and non-www versions resolve to one preferred host. Check that the server returns correct headers for each language, including content-language where used, and that error pages return real 404 status codes.

Hosting location matters less than it once did, but response time still matters. A CDN with Gulf edge locations reduces delays for users in Saudi Arabia, the UAE and Qatar, especially for image-heavy pages.

## Prioritising the findings

An audit produces a long list, and not every issue deserves the same urgency. Group findings by impact and effort. Problems that block crawling or indexing of whole language versions come first, followed by canonical and hreflang conflicts, then speed and template issues, then smaller on-page improvements.

Write each finding in a form a developer can act on: the issue, the affected URLs or templates, the cause, the fix and how to test it. Clear tickets turn an audit into results, while vague recommendations sit unresolved. When the audit points to deeper structural problems, the [website restructuring SEO checklist](/blog/website-restructuring-seo-checklist) covers architecture and template changes after launch.

## Monitoring after the audit

Technical health changes with every release. Set up regular crawls, check Search Console indexing and Core Web Vitals reports monthly, and review hreflang and canonical tags after any template change. Multilingual sites benefit from a short release checklist that developers run in every language before deploying.

Track results by language and country. Rising impressions and clicks for Arabic pages after fixes confirm that the audit worked, while a sudden drop in one language usually points to a new technical problem. Catching it in days rather than months protects rankings that took a long time to build.

A regular [SEO audit and strategy review](/services/seo-audit-strategy) brings technical health, content and authority together, so multilingual sites keep growing in every market they serve.
