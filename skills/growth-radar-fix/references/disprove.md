# When the radar is wrong

Any route can end here. A row is a hypothesis, and the data or the live site can contradict it.

## Spot it
- The window is wrong: the row's numbers do not match the same metric over the window it claims (`evidenceWindowEnd`).
- Bots were counted: the traffic behind the row comes from crawlers, monitors or your own checks.
- The data is stale or missing: `get_ingest_health` shows a gap, or the row is `stale:true`.
- The page changed after the evidence was taken, so the row describes the old page.
- The check misread the page: the element it says is missing is in the HTML the server sends.

## Dismiss with the number
- `update_recommendation action="dismiss"` with `reasonCode` `wrong` (the row should never have been filed: the data contradicts it, a cited "publisher" is a rival or writes in another language, another page of the site owns the search, nobody was measured searching for it), `already_done` (it is fixed and live), `not_relevant` (a true finding that cannot apply to this site) or `not_worth_it` (the effort beats the gain). Pick `wrong` whenever the detector misread something: only that tells Growth Radar its detector misread the site.
- Put the disproving number in `reason`: the impressions, the position, the bytes, the timing, or the date of the change. "Not real" on its own teaches nobody anything.
- A dismissal is permanent and stops the row coming back every week. Tell the owner what the radar misread, so it can be reported and the detector fixed.
