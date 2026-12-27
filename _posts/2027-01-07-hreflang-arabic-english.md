---
layout: insight
slug: "hreflang-arabic-english"
title: "Hreflang for Arabic and English Websites: A Practical Setup Guide"
meta_title: "Hreflang for Arabic and English Sites: Setup Guide | Chrysaleon"
description: "How to set up hreflang for Arabic and English websites: language and region codes for Saudi Arabia, the UAE and Qatar, return links, x-default, canonicals, sitemaps and the mistakes that hide Arabic pages."
date: 2027-01-07
category: "Technical SEO"
read_time: "13 min read"
card_summary: "Language codes, Gulf region codes, return links and x-default: how to set up hreflang so the right Arabic or English page ranks in each market."
excerpt_text: "Hreflang decides whether a searcher in Riyadh sees your Arabic page or your English one, and whether Dubai visitors land on the UAE version or the Saudi version. Here is how to set it up correctly for Arabic and English websites, with code examples and the mistakes to avoid."
banner_image: /assets/blog/hreflang-arabic-english/banner.jpg
cover: "/assets/blog/hreflang-arabic-english/cover.jpg"
cover_alt: "Hreflang for Arabic and English websites"
key_points:
  - "Hreflang tells Google which language and country each page version serves"
  - "Use ar and en for language, with SA, AE or QA only when versions differ by country"
  - "Every page must list itself and all its alternates, and each link must be returned"
  - "Canonicals, sitemaps and internal links must agree with hreflang"
checklist:
  - "Every language version on its own indexable URL"
  - "Language codes in ISO 639-1, such as ar and en"
  - "Region codes in ISO 3166-1, such as SA, AE and QA, only where needed"
  - "Each page lists itself and every alternate"
  - "Return links present on every alternate"
  - "Fully qualified URLs with https"
  - "An x-default pointing to a fallback or selector page"
  - "Self-referencing canonical on every version"
  - "One hreflang method used consistently across the site"
  - "Search Console checked by country after launch"
faq:
  - question: "Do I need hreflang for a site with only English and Arabic?"
    answer: "Hreflang is useful even with two languages, because it helps Google show the Arabic page to Arabic searchers and the English page to English searchers. Google can often work out the language on its own, but hreflang removes the guesswork, especially when the Arabic pages are new."
  - question: "Should I use ar or ar-SA in hreflang?"
    answer: "Use ar when one Arabic version serves every Arabic-speaking market. Use region codes such as ar-SA and ar-AE only when you have separate pages for each country, with differences such as prices, contact details or products."
  - question: "Does hreflang help my pages rank higher?"
    answer: "Hreflang does not raise rankings directly. It helps Google show the most suitable version of a page to each searcher, which improves click-through rates and conversions, and it reduces the chance that one version competes with another."
  - question: "Can I use hreflang and a canonical tag together?"
    answer: "Yes. Each language version should have a canonical pointing to itself, and hreflang should connect the versions. Pointing every version's canonical to the English page cancels the hreflang and removes the Arabic pages from search."
  - question: "Where should I add hreflang: in the HTML or the sitemap?"
    answer: "Both methods work equally well for Google. HTML link elements suit smaller sites, while sitemaps suit large sites with many pages and languages. Choose one method and use it consistently across the site."
cta_heading: "Want your Arabic pages showing in the right markets?"
cta_text: "Chrysaleon sets up and audits hreflang for English and Arabic websites across Saudi Arabia, the UAE and Qatar, working alongside your developer from code to Search Console. Fill out the contact form with your website to receive a first hreflang review within two working days."
cta_button: "Request a hreflang review"
related_service: "technical-on-page-seo"
related_articles:
  - "technical-seo-audit-checklist"
  - "arabic-keyword-research"
  - "saudi-arabia-seo-guide"
---
A bilingual website can hold excellent Arabic pages and still lose Arabic searchers to its own English version. A Saudi buyer searches in Arabic and lands on the English homepage. A Dubai visitor sees the Saudi pricing page. A Qatari user finds the right content in the wrong language. Hreflang fixes those mismatches by telling Google which version of a page serves which language and country, and getting it right is a core part of [technical SEO for bilingual websites](/services/technical-on-page-seo).

## What hreflang does

Hreflang is an annotation that connects equivalent pages in different languages or for different regions. It tells Google that the English page about a service and the Arabic page about the same service are versions of one another, and which audience each one serves. Google then shows the version that best matches each searcher's language and location.

Hreflang does not translate content, raise rankings directly or force Google to show a page. It works as a strong hint. When the hint is clear and consistent, Google usually follows it. When it conflicts with canonicals, sitemaps or internal links, Google may ignore it.

The Gulf makes the signal especially valuable. Saudi Arabia, the UAE and Qatar each search in both Arabic and English, often for the same services, and many brands run pages for more than one country. Without hreflang, Google has to infer which page suits a bilingual searcher in Jeddah or Abu Dhabi, and its guess may send buyers to the version with the wrong currency, the wrong phone number or the wrong language.

Google's documentation on [localized versions of pages](https://developers.google.com/search/docs/specialty/international/localized-versions){:target="_blank" rel="noopener"} remains the reference for hreflang rules, and every setup should follow it closely.

## When an Arabic and English site needs hreflang

Hreflang helps any site with the same content in more than one language. It matters most in these situations:

- English and Arabic versions target the same countries, such as Saudi Arabia and the UAE
- The site has separate versions for different Gulf countries, with different prices or contact details
- Arabic pages are new and receive fewer links than the English versions
- Search Console shows English pages appearing for Arabic queries, or the reverse
- The site also serves other languages, such as Turkish, French or Russian

Sites with only one language and one market do not need hreflang. Sites with partial translations should add hreflang only for pages that exist in both languages.

## Language and region codes

Each hreflang value contains a language code and, optionally, a region code. The language code uses ISO 639-1, which gives ar for Arabic and en for English. The region code uses ISO 3166-1 Alpha 2, which gives SA for Saudi Arabia, AE for the United Arab Emirates, QA for Qatar, KW for Kuwait, BH for Bahrain and OM for Oman.

Combine them with a hyphen, as in ar-SA or en-AE. The language always comes first, and the region is optional. A region on its own is invalid: a value of AE without a language does not work, and some region codes clash with language codes, so Google reads them as languages instead.

Google ignores codes that do not exist in the ISO lists. Common mistakes include writing UK instead of GB, inventing codes for the Gulf or the Middle East, and using country names instead of codes. Codes are not case sensitive, though writing the region in capitals, as in ar-SA, keeps them easy to read.

## Choosing between ar and ar-SA

Use language-only codes when one version serves everyone who speaks that language. A brand with one Arabic version for all Gulf countries should use ar, and one English version should use en. Google will then show the Arabic page to Arabic speakers wherever they are.

Use language and region codes when versions differ by country. A retailer with separate Saudi and UAE pages, each with local prices, delivery details and phone numbers, should use ar-SA and ar-AE for the Arabic versions and en-SA and en-AE for the English ones. Adding a plain ar version as well, pointing to the main Arabic page, catches Arabic speakers in countries without their own version.

Avoid creating country versions that differ only in the country name. Google may treat near-identical pages as duplicates, and they split authority without adding value. Country versions earn their place when they carry real local differences.

![Hreflang codes for Gulf markets](/assets/blog/hreflang-arabic-english/image-1.jpg)

## The three ways to add hreflang

Google supports three methods, and all three work equally well. Choose one and use it consistently, because mixing methods across the site makes errors harder to find.

### HTML link elements

Add link elements to the head of every page. Each page lists itself and every alternate version, with fully qualified URLs. For a service page in English and Arabic serving all markets, the head of both pages would contain:

```html
<link rel="alternate" hreflang="en" href="https://example.com/services/interior-design/" />
<link rel="alternate" hreflang="ar" href="https://example.com/ar/services/interior-design/" />
<link rel="alternate" hreflang="x-default" href="https://example.com/services/interior-design/" />
```

HTML annotations suit small and medium sites, where templates can generate the tags automatically from the content management system.

### HTTP headers

For files without an HTML head, such as PDF brochures, add hreflang in the HTTP Link header. The format follows the same rules, with each alternate listed in the header. Most brands need this method only for downloadable documents in more than one language.

### XML sitemaps

Large sites often add hreflang through sitemaps. Each URL entry lists all its alternates, including itself, using xhtml:link elements. Sitemaps keep page code lighter and make bulk changes easier, though they need careful generation so every entry stays in sync with the live pages.

```xml
<url>
  <loc>https://example.com/ar/services/interior-design/</loc>
  <xhtml:link rel="alternate" hreflang="ar" href="https://example.com/ar/services/interior-design/" />
  <xhtml:link rel="alternate" hreflang="en" href="https://example.com/services/interior-design/" />
  <xhtml:link rel="alternate" hreflang="x-default" href="https://example.com/services/interior-design/" />
</url>
```

The sitemap needs the xhtml namespace declared at the top, and the English URL needs its own entry listing the same alternates.

## Return links and self-references

Every hreflang annotation needs a return link. If the English page points to the Arabic page, the Arabic page must point back to the English page. Google ignores annotations that are not confirmed in both directions.

Every page must also list itself. The set of hreflang annotations should be identical on every version of the page, including the page's own URL. Missing self-references and missing return links are the most common hreflang errors on bilingual sites, usually because the Arabic template was built separately from the English one.

## Using x-default

The x-default value names the page Google should show when no other version matches the searcher's language or location. Many sites point x-default to the English version, which suits audiences who speak neither Arabic nor any other language the site offers. Sites with a language or country selector page can point x-default there instead.

Include x-default on every page in the set, alongside the other annotations, and make sure the x-default page returns its own hreflang annotations as well.

## Hreflang and canonical tags

Canonical tags and hreflang must work together. Each language version should carry a canonical tag pointing to itself. The Arabic page's canonical points to the Arabic URL, and the English page's canonical points to the English URL. Hreflang then connects the two.

A canonical that points from the Arabic page to the English page tells Google that the Arabic page is a duplicate, and Google may drop it from search entirely. The hreflang annotations on that page then lose their effect. Check canonicals on every template whenever hreflang is added or changed.

## Country versions in the Gulf

Many Gulf brands serve several countries with one site. A clear setup might use subfolders such as /sa-ar/, /sa-en/, /ae-ar/ and /ae-en/, each annotated with matching hreflang codes. Each country version should show local prices in riyals or dirhams, local phone numbers, local addresses and any country-specific rules or products.

Brands expanding from one Gulf market into another can start with language-only codes and add country versions later, once they have real local content. The [Saudi Arabia SEO guide](/blog/saudi-arabia-seo-guide) explains the local signals that make a Saudi version worth building, from riyal pricing to local trust marks.

Sites that also serve Türkiye or other markets follow the same pattern with their own codes, such as tr for Turkish. The [Gulf SEO checklist for Turkish brands](/blog/turkish-brands-gulf-seo) covers how brands from Türkiye can structure Turkish, English and Arabic versions together.

![How hreflang connects language versions](/assets/blog/hreflang-arabic-english/image-2.jpg)

## Common hreflang mistakes on Arabic and English sites

- Missing return links on the Arabic version
- Missing self-referencing annotations
- Canonicals on Arabic pages pointing to English pages
- Invalid codes such as ar-GCC, en-UK or region-only values
- Relative or protocol-less URLs instead of fully qualified ones
- Hreflang pointing to redirected, noindexed or broken URLs
- Annotations on pages that exist in only one language
- Mixing HTML and sitemap methods with conflicting values
- Hreflang pointing to the Arabic homepage instead of the equivalent page

Each mistake weakens or cancels the signal. Fixing them usually takes template changes rather than page-by-page edits, so a developer brief that lists the exact pattern needed for every template saves time.

## Hreflang for blogs and articles

Blog sections create a special challenge. Many bilingual sites publish some articles in both languages and others in only one. Hreflang belongs only on articles that have a true equivalent in the other language, covering the same topic for the same purpose. An Arabic article written for Gulf readers on a related but different topic is not an alternate of the English article, and linking them with hreflang confuses the signal.

Category pages, tag pages and blog archives follow the same rule. When the Arabic blog archive lists different articles from the English archive, the two archive pages can still carry hreflang to each other, because they serve the same purpose in each language. Individual articles need their own decision.

Keep track of which articles have equivalents. A simple content inventory, with a column for the matching URL in each language, makes hreflang generation reliable and shows which popular English articles deserve an Arabic version next.

## What hreflang cannot fix

Hreflang solves a specific problem: showing the right version to the right searcher. It cannot make a weak page rank, and it cannot replace local signals. An Arabic page with little content, few internal links and no external links may still struggle, even with perfect annotations.

Hreflang also cannot override the searcher's own choices. A user who searches in English from Riyadh may still see the English page, because their query language signals a preference. Google weighs the query, the user's settings and location together, and hreflang helps it choose among versions rather than forcing a result.

Finally, hreflang cannot fix duplicate content between country versions that barely differ. When the Saudi and UAE English pages are identical apart from the country name, Google may choose one as canonical and show it in both markets. Real local differences, such as prices, delivery terms, contact details and local proof, give each version a reason to exist.

## Reading hreflang reports

Crawler reports group hreflang issues into a few categories. Missing return links show pages that point to an alternate without being confirmed. Non-canonical targets show annotations pointing to URLs whose canonical points elsewhere. Non-200 targets show annotations pointing to redirects, broken pages or blocked URLs. Inconsistent language codes show values that differ between the page and its alternates.

Work through the categories in order of scale. A single template error can create thousands of missing return links, and fixing the template clears them all at once. Recheck the site after each fix, because one correction sometimes exposes another issue that the first error was hiding.

## Hreflang on JavaScript-heavy websites

Sites built with JavaScript frameworks sometimes inject hreflang tags after the page loads. Google can render JavaScript, but hreflang added late is easier to miss and harder to debug. Wherever possible, include hreflang in the server-rendered HTML or in the sitemap.

Check the rendered HTML with the URL Inspection tool in Search Console. The tags should appear in the head of the rendered page, with the correct URLs and codes. Single-page applications that change language without changing the URL cannot support hreflang properly, because each version needs its own URL.

## Hreflang and Arabic URLs

Arabic URL slugs contain non-Latin characters, which browsers encode as long strings of percent signs and letters. Hreflang works with both forms, but the URL in each annotation must match the live URL exactly. Generate hreflang from the same source as the canonical URL, so encoding stays consistent across tags, sitemaps and internal links.

Trailing slashes, uppercase letters and www versions cause the same kind of mismatch. A tag pointing to a URL without a trailing slash, when the live page redirects to a version with one, points Google to a redirect instead of a page.

## Testing hreflang

Test before and after launch. Crawlers such as Screaming Frog and Sitebulb report missing return links, invalid codes, non-canonical targets and broken URLs across the whole site. Spot-check key pages manually by viewing the page source and confirming that every annotation is present and correct.

After launch, use Search Console to see how each version performs. Filter the performance report by country and by page, and check whether Arabic pages receive impressions from Arabic searchers in the target markets. English pages ranking for Arabic queries in Saudi Arabia, or Saudi pages ranking in the UAE, signal hreflang problems or weak local signals.

The [technical SEO audit checklist for multilingual websites](/blog/technical-seo-audit-checklist) places hreflang within a wider audit of crawling, indexing and templates, which helps when problems have more than one cause.

## Hreflang, content and keywords

Hreflang only works well when each version deserves to rank. An Arabic page translated word for word from English, with English metadata and no local detail, gains little from perfect hreflang. Native writing, Arabic metadata and keywords researched for each country give Google a strong page to show.

Arabic searchers often use spelling variants and Gulf vocabulary that a translation misses. The guide to [Arabic keyword research](/blog/arabic-keyword-research) explains how to find the terms buyers actually type, so the Arabic version targets real searches from the start.

## Maintaining hreflang over time

Hreflang breaks quietly. New pages are published in one language only, URLs change during redesigns, and developers update one template but not the other. Add hreflang checks to every release checklist, and crawl the site after each major update.

When a page is removed in one language, remove its hreflang annotations from every alternate, or point them to a suitable replacement. When a new language or country version launches, add it to every existing page in the set at the same time. Planning these steps as part of [international SEO and localization](/services/international-seo-localization) keeps every market's pages connected as the site grows.

## A quick hreflang setup plan

For most Arabic and English websites, a clean setup follows a short sequence. Decide whether you need language-only or country versions. Build one URL for each version, with a self-referencing canonical. Choose HTML tags or sitemaps, and generate the annotations automatically from the content management system. Add x-default. Test every template with a crawler, fix any errors, then submit sitemaps and monitor Search Console by country.

Done carefully once, hreflang becomes routine maintenance rather than a recurring problem, and every searcher reaches the version of the page written for them.
