# Website Builder Migration Risk Register

Use this register before moving a small-business website between builders, agencies or hosting providers. The goal is to protect the URLs, evidence and measurement that already support the business.

| Risk | Evidence to capture before the move | Control |
| --- | --- | --- |
| URL loss | Crawl the current sitemap and export important URLs | Keep a redirect map and test every priority URL |
| Search metadata loss | Save titles, descriptions, canonicals and robots behavior | Compare the new source against the export before release |
| Content loss | Export page text, media, alt text and downloadable files | Keep a versioned archive and sample-check every page type |
| Analytics gap | Record property, stream, consent mode and event names | Run a privacy-safe test visit and confirm events after launch |
| Structured data break | Save the JSON-LD blocks and validation results | Revalidate Article, FAQ and Organization markup on the new pages |
| Access regression | Record robots.txt, sitemap, status codes and bot access | Test anonymous HTTP responses from the public internet |
| Ownership confusion | List domain, repository, hosting and account owners | Put recovery contacts and export rights in the handoff record |

## Release gate

Do not switch the canonical domain until the new site has passed a crawl, redirect test, accessibility review, analytics test and human review of the highest-value pages. Keep the old site available during the verification window when the platform allows it.

For an evidence-first checklist covering ownership, search controls and measurement, see the [TryInstantSite AI website builder evaluation guide](https://tryinstantsite.com/guides/ai-website-builder-evaluation-guide.html).
