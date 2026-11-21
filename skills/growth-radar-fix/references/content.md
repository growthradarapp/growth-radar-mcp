# Route: content

Rows that ask for a new page or a rewrite: page plans, content gaps, rising searches, topics where rivals publish more, thin or templated pages, text that reads machine-written.

## Prove it real
- A new-page idea needs real search impressions behind it (`get_search_performance`) and no existing page that already answers the same intent; `get_topics` names the closest page the site already has for each topic. Search suggestions alone are a lead, not demand.
- A page plan with no written brief, or with almost no search demand behind it, is not work yet: leave it open with that reason or dismiss as `not_worth_it` with the impressions.
- A page that tells search engines not to index it gets no page plan.
- Read the searches the way the snippets route does: operator searches, the site's own name and another product's name are not demand for a new page.

## Fix
- Write for the person behind the search: answer the question in the first lines, then the detail, in the site's own voice. Read two of the site's best pages first and match them.
- Every fact comes from the business. Leave out what you cannot source rather than invent it.
- Link the new page from the pages that already rank for nearby searches, and add it to the sitemap.
- A rewrite of a thin page keeps its URL. Merge near-duplicate templated pages into one, with redirects from the rest.

## Verify
- The page is live, returns 200, is in the sitemap, and is not blocked from indexing. Submit it with `submit_urls` when the site has IndexNow.

## Record
- One intervention per page, with the page path as the surface and `metric` copied from the row's `fix`.
