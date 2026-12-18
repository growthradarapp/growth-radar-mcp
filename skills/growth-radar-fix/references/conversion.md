# Route: conversion

Rows about what visitors do on the page: funnel drop-offs, rage and dead clicks, script errors, quick exits, scroll cliffs, forms people abandon, a weak first screen, segments that convert worse. Rows titled "App issue on …" come from the site's own error tracker, host or repo: an unresolved error, a failed production deploy, a failing workflow or an open security alert.

## Prove it real
- `run_funnel`, `get_paths` and `list_events` for the row's window, bots excluded. A drop to about zero usually means the event stopped firing: check the tracking call before touching the page.
- If a funnel step is one event that covers several actions (a form sent and a chat tap under one name), its numbers mean nothing yet. Split it into one event per action first, as in tracking.md, then read the drop.
- A rage or dead click names an element. Open the page, click it, and see what a visitor sees. A choice that is already selected and does nothing when clicked again is normal, not a dead click.
- A script error: reproduce it in a browser on the production page and read the stack before you change code.
- An "App issue" row: open `evidence.link` and read the newest event. If `evidence.last_seen` is more than 7 days old and nothing new arrived, the issue already meets its own verify line: resolve it in the tracker and complete the row. A deploy, ci or security row (`evidence.category`) follows `evidence.fix_steps` instead of the steps here. Every "App issue" row, deploy, ci and security included, is recorded once shipped as `record_intervention` kind bugfix, metric errors: send the row's `fix.record`.

## Fix
- Fix the cause the row names, on the page it names: make the clicked thing work or stop looking clickable, shorten the form, move the main action into the first screen, fix the broken step.
- A change to wording, layout or offer is a product choice. Run it as an experiment with `create_experiment` (control first, a goal event) instead of shipping it to everyone.

## Verify
- Walk the exact flow in production on the device the row is about (phone or desktop) and confirm the step works.
- For an experiment, check that both variants render and the goal event fires.

## Record
- `metric` copied from the row's `fix`. One intervention per page or flow.
