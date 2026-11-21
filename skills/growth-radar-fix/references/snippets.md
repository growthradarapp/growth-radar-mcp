# Route: snippets

Rows about how a page looks in search results: low click-through for its position, titles and descriptions that are too long or too short, a page just below the top three, a search feature taking the clicks.

## Prove it real
- In full detail the row carries `page`: the searches the page shows for and the title and description it serves now, read live. Start from that, then `get_search_performance` for the same window.
- Count only searches that show real demand. Searches typed with operators (quotes, brackets, `site:`, `inurl:`) are someone checking rankings. A search for the site's own name is the homepage's demand, not a deep page's. A search for another product's name is not demand for this page.
- Read the repo for a freeze or grading window on titles and descriptions (a list of frozen pages, a CI check, a note in the agent rules). A page whose title or description changed recently, or that is frozen, waits until the last change has had time to be measured: leave the row open with that reason.
- Check that search engines still index the page and that impressions are steady. Rewriting the snippet of a page that is dropping out of the index measures nothing.

## Fix
- Rewrite the title and description for the searches that bring the impressions, keeping the words people actually typed. One page per pull request, so each change is graded on its own.
- Change only the snippet. Leave the headline and body alone unless the row says the page fails the search intent.

## Verify
- Fetch the production page and read the served `<title>` and meta description. A framework that sets them at runtime may serve something different from the source file.

## Record
- One `record_intervention` per page, with the page path as the surface and the row's `metric`. Record it on the day it went live.
