# Route: tracking

Rows about measurement: no tracker on the site, signups or sales not counted, a conversion goal missing, sale details missing, an analytics property not receiving data.

## Prove it real
- `get_ingest_health` says whether data arrives at all. `list_events` shows which events fire and when they last did.
- A sudden drop is a measurement gap until ingest health says otherwise.

## Fix
- Follow the `connect` item's `setup.steps` from `list_apps` when there is one. "Signup and sale tracking" ends in `set_funnel`: do it before any funnel or conversion row on the same site.
- Fire each event at the moment it happens (after the signup succeeds, after the payment is confirmed), not on the button click, and include the fields the row asks for, such as order value and currency.
- Give each distinct action its own event, named for what happened: `lead_form_submitted`, `signup_completed`, `purchase_completed`, `demo_booked`. Never one shared event such as `generate_lead` or `cta_click` told apart by a `method` or `type` prop, because a form sent, a chat or phone tap and a paid plan differ in what they are worth. A tap that only opens something is `<thing>_click` (`whatsapp_click`, `phone_click`) and is never the lead or the sale.
- Send as much detail as props as you have: which form, plan, product or button, value and currency when they are real, plus `page` (the path it fired on) and `landing_page` (the first page of the visit, saved once per session). Never a name, email, phone or anything the visitor typed.
- When `get_conversion_setup` reports `lumped_event` on a goal, split the event in the site's code this way, deploy, then point the goal at the new outcome event with `set_conversions` and keep the clicks as separate goals.
- Add tracking through the site's existing analytics setup. Change nothing in payment or auth logic: read their results, never their code paths.

## Verify
- Trigger the event in production yourself and see it arrive with `list_events` within a few minutes.
- `run_funnel` shows the new step with a count above zero.

## Record
- Usually there is no site metric to grade: complete the row once the event arrives. Record an intervention only when the row's `fix.record` is not null.
