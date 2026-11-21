# Route: account

Rows done in a dashboard rather than in code: free listings and directories, search console or webmaster settings, an ad or merchant account, connecting a data source, a knowledge-base entry for the brand, a revenue or tech suggestion the owner approved.

## Prove it real
- Owner suggestions wait for the owner's approval before an agent acts. Check the row's status and the owner's preferences from `get_fix_plan`.
- Check whether it is already done: search the directory for the business, open the setting and read its current value.
- Link the brand to a knowledge-base entry only when one already exists for this brand. Never create one to close a row.

## Fix
- If you can drive a browser where the owner is already signed in, do the dashboard step yourself: open the page, change the setting, save, then read the value back.
- Hand to the owner only what needs them personally: a one-time code, an identity or phone check, a payment, accepting new terms. Say exactly which screen and which field, then carry on with the rest.
- Use only the owner's own session in their own browser. Signing in to the account elsewhere is the owner's job, and copying session cookies into another browser can sign them out of their accounts.
- A listing uses the business's real name, address and description, the same wording on every listing.

## Verify
- Reload the page and read the saved value, or open the public listing and see it there. A listing under review is not live yet: `reopen` with the reason "waiting on directory review" rather than completing it.

## Record
- Complete the row once the change is visible. Record an intervention only when the row's `fix.record` is not null; a dashboard setting often has no page metric to grade.
