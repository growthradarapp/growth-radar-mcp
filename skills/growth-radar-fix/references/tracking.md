# Route: tracking

Rows about measurement: no tracker on the site, signups or sales not counted, a conversion goal missing, sale details missing, an analytics property not receiving data.

## Prove it real
- `get_ingest_health` says whether data arrives at all. `list_events` shows which events fire and when they last did.
- A sudden drop is a measurement gap until ingest health says otherwise.

## Fix
- Follow the `connect` item's `setup.steps` from `list_apps` when there is one. "Signup and sale tracking" ends in `set_funnel`: do it before any funnel or conversion row on the same site.
- Fire each event at the moment it happens (after the signup succeeds, after the payment is confirmed), not on the button click, and include the fields the row asks for, such as order value and currency.
- Add tracking through the site's existing analytics setup. Change nothing in payment or auth logic: read their results, never their code paths.

## Verify
- Trigger the event in production yourself and see it arrive with `list_events` within a few minutes.
- `run_funnel` shows the new step with a count above zero.

## Record
- Usually there is no site metric to grade: complete the row once the event arrives. Record an intervention only when the row's `fix.record` is not null.
