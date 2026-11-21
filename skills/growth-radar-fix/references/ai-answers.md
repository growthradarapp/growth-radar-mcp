# Route: ai-answers

Rows about showing up in AI answers: AI crawlers that stopped visiting, pages crawled but never cited, citations that bring no visits, a rival named where the site should be, `llms.txt`, and passages too long or too vague to quote.

## Prove it real
- `get_ai_crawlers` shows which AI crawlers visit and whether their addresses verify; `get_ai_arrival` shows, per page, crawler hits, the AI questions that listed it and the visits AI answers sent. Read the row's window against them.
- A crawler that stopped visiting may be blocked: check `robots.txt`, the host's bot settings and any firewall rule before writing content. Requests that claim to be an AI crawler but fail verification are fakes: rate-limit or challenge those in front of the site, never the crawler's name itself, which the real one shares.
- `get_fact_check` compares what AI answers say about the business with the site's own pages. A `conflict` is fixed at its source on the site, not by adding a new page.

## Fix
- Write so a passage can be quoted on its own: the answer first, in a sentence or two, then the detail. One topic per section, under a heading phrased the way people ask.
- Keep facts current and consistent across pages (prices, plans, opening hours, the product's name). Put a real date only where the content changed.
- `llms.txt` lists the pages worth reading, each with one plain line on what it holds. Publish it at the site root and make sure it returns plain text.
- Every claim on the page comes from the site or the business's own material. Invented statistics or quotes get the page dropped from answers.

## Verify
- Fetch the production page as a crawler would (no JavaScript) and confirm the new passage is in the HTML.

## Record
- `metric` copied from the row's `fix`. One intervention per page changed.
