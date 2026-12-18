# Route: account

Rows done in a dashboard rather than in code: free listings and directories, search console or webmaster settings, an ad or merchant account, connecting a data source, a knowledge-base entry for the brand, a revenue or tech suggestion the owner approved.

## Prove it real
- Owner suggestions wait for the owner's approval before an agent acts. Check the row's status and the owner's preferences from `get_fix_plan`.
- Check whether it is already done: search the directory for the business, open the setting and read its current value.
- Link the brand to a knowledge-base entry only when one already exists for this brand. Never create one to close a row.

## Fix
- Dashboard and account steps are the owner's to do. Say exactly which screen and which field, with the value to enter, then carry on with the rest.
- A listing uses the business's real name, address and description, the same wording on every listing.

## Verify
- Ask the owner to confirm the saved value, or open the public listing and see it there.
- A listing is done when the directory confirms the submission, even while it is still in review: complete it then. If it is not live after the directory's stated review time, the row comes back once on its own; then open the listing, and if it is public add its URL to the homepage `sameAs` list and complete it again, or dismiss it if the directory turned it down.

## Record
- Complete the row once the change is visible, or for a listing once the submission is confirmed. Record an intervention only when the row's `fix.record` is not null; listings and most dashboard settings have no page metric to grade, so theirs is null.
