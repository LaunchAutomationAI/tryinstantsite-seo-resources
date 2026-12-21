# AI search readiness acceptance test

Use this test before calling a small-business website ready for search assistants, answer engines or human visitors. A page should be useful and verifiable first. Search appearance and AI citations are outcomes to measure, not promises to make.

## Test the public page

| Check | Evidence to record | Pass condition |
| --- | --- | --- |
| Canonical URL | Final URL and canonical element | One public canonical address resolves with HTTP 200 |
| Main answer | The first paragraph | It answers the page question in plain language without a sales claim |
| Business facts | Source document or owner confirmation | Name, services, pricing and contact details are current |
| FAQ answers | Question and answer pairs | Each answer is visible, specific and supported by the page |
| Structured data | JSON-LD type and validator result | Markup describes the visible content and has no invented fields |
| Crawl access | robots.txt and response headers | Search crawlers can reach the page and its important assets |
| Internal links | Source and destination URLs | The page is linked from a relevant hub and links to the next useful answer |
| Measurement | Analytics and search property | The page has a documented measurement path without personal data in parameters |

## Check an AI answer without fabricating a result

Run the same neutral question in each answer engine on separate dates. Save the date, exact prompt, answer excerpt, cited sources, and whether the answer is accurate. Do not claim a citation when the engine does not cite the site. Do not treat a single answer as a ranking guarantee.

| Date | Engine | Prompt | Cited URL | Accurate | Follow-up |
| --- | --- | --- | --- | --- | --- |
|  |  |  |  |  |  |

## Fix order

1. Correct unsupported or inconsistent facts.
2. Make the canonical page public and crawlable.
3. Put the direct answer before the marketing copy.
4. Add visible FAQs and matching structured data.
5. Link related guides together with descriptive anchor text.
6. Recheck Search Console, Bing and analytics after the page has had time to be crawled.

Related guide: https://tryinstantsite.com/guides/how-to-make-website-ai-agent-ready.html

