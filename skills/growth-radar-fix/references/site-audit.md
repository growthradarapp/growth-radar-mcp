# Route: site-audit

Rows from the site audit and crawl: broken links and redirects, pages missing from the index, crawl errors, canonical and heading structure, social preview tags, structured data, security headers, the IndexNow key file.

## Prove it real
- `get_audit` holds the failing check and the URL it ran on; `get_site_issues` holds dead links and each URL's indexing state. Fetch that URL in production and look for the exact element the check names.
- If the page changed after the row's `evidenceWindowEnd`, the audit saw the old page: dismiss as `already_done` with the date of the change. A site-audit check dismissed as `already_done` comes back if a measurement taken after the dismissal still fails it, so be sure it is really live.
- Check the HTML the server sends, not the page after scripts run, because crawlers read the first.

## Fix
- Fix it once in the shared layout or template when the check fails on many pages, and on the page itself when it fails on one.
- Structured data snippets are templates. Fill each field only from the site or the business's own profiles, leave out a field that has no real value, and never ship a placeholder.
- A redirect points at the closest live page, not the homepage. A broken internal link is fixed where it is written.
- Security headers go where the site already sets headers (framework config, host config, server). Test that the page still loads its scripts, fonts and embeds after a content security policy.
- IndexNow: commit the key file, confirm it is served, then submit the changed pages with `submit_urls`.

## Verify
- Fetch the production URL and read the fixed element in the raw HTML or response headers.
- At the end of the run, `verify_fixes` re-checks open rows against a fresh audit and says which are fixed and which are still open.

## Record
- `metric` copied from the row's `fix`. A sitewide template fix is one intervention with surface `sitewide`; IndexNow is one intervention per pinged page, with that page's path as the surface.
