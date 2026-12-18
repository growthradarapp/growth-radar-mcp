# Route: ai-answers

Rows about showing up in AI answers: AI crawlers that stopped visiting, pages crawled but never cited, citations that bring no visits, a rival named where the site should be, and passages too long or too vague to quote.

## Prove it real
- `get_ai_crawlers` shows which AI crawlers visit and whether their addresses verify; `get_ai_arrival` shows, per page, crawler hits, the AI questions that listed it and the visits AI answers sent. Read the row's window against them.
- A crawler that stopped visiting may be blocked: check `robots.txt`, the host's bot settings and any firewall rule before writing content. Requests that claim to be an AI crawler but fail verification are fakes: rate-limit or challenge those in front of the site, never the crawler's name itself, which the real one shares.
- `get_fact_check` compares what AI answers say about the business with the site's own pages. A `conflict` is fixed at its source on the site, not by adding a new page.
- `get_entity_map` drafts a facts page (entity map) from passages quoted on the site's own live pages, with HTML and JSON-LD to paste, and checks a published one. Suggest it only when its recommendation is open; never add a fact the site does not state.
- A row titled "AI already cites <site> for …" asks for a mention on that publisher's pages. Read the cited pages; if that site sells what this one sells, dismiss it as a competitor. Any outreach (a guest piece, a data point, a place on their list) waits for the owner's approval, and you record no intervention for it.

## Fix
- Write so a passage can be quoted on its own: the answer first, in a sentence or two, then the detail. One topic per section, under a heading phrased the way people ask.
- Keep facts current and consistent across pages (prices, plans, opening hours, the product's name). Put a real date only where the content changed.
- Every claim on the page comes from the site or the business's own material. Invented statistics or quotes get the page dropped from answers.

## Verify
- Fetch the production page as a crawler would (no JavaScript) and confirm the new passage is in the HTML.

## Record
- `metric` copied from the row's `fix`. One intervention per page changed.
