# Route: speed

Rows about page speed and real-visitor timings: largest paint (`lcp_ms`), layout shift (`cls`), input delay (`inp_ms`), lab scores and slow-page engagement gaps.

## Prove it real
- Read the live HTML and the repo's git history before anything else. The fix may already be live, and the audit also lists scripts that download after the page has loaded (analytics tags deferred to the load event), which cost visitors nothing.
- A site-wide field metric (real-visitor speed for the whole origin) does not name a page. Break it down per page with `get_web_vitals` before you pick one to fix.
- Unused code that sits entirely in the framework runtime (React, the framework's own client chunks) is not the site's to remove.
- A saving of almost nothing on a page that is already fast is not worth a change: dismiss it as `not_worth_it` with the measured time and the claimed saving.

## Fix
- Change the one thing that dominates the metric on that page: the hero image's size, format and priority for largest paint; reserved space for images, embeds and late fonts for layout shift; long tasks in click and key handlers for input delay.
- Keep what the visitor sees the same. A speed fix adds no spinner, skeleton or restyle; propose a loading state separately if one is needed.

## Verify
- Run the page through a lab check before and after on the production URL, and compare the same metric the row names.
- Real-visitor timings take days to move, so the lab result plus the live HTML is the ship-time proof; the 28-day grade settles the rest.

## Record
- `metric` is the row's own (`lcp_ms`, `cls` or `inp_ms`), copied from the row's `fix`.
- `lcp_ms` and `cls` take their baseline from real-visitor timings on the page, or from lab runs when the surface is `/`. `inp_ms` reads real-visitor timings only. A reply that says NO BASELINE grades as no_data: read `baselineSource` before moving on.
