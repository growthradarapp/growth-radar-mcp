# Route: email

Rows titled "Email: …" come from the site's own email sending service: sender records (SPF, DKIM) failing, inbound mail not arriving, a bounce or spam-complaint rate near the line where the service pauses the whole account, or sends being refused. A pause stops sign-up, password and alert mail too, so treat a bounce or complaint row as a risk to signups.

## Prove it real
- Read the row's `evidence`: `domain`, `check`, `numbers`. Open the sending service's dashboard (domains page or logs) and confirm the same domain shows the same state today. A domain that now reads verified, or a rate that has dropped back under the line, means the row is stale: complete it with that reading.
- A record that is not used can fail harmlessly (an open- or click-tracking record while tracking is off). Those never become rows; if one did, dismiss it with that reason.

## Fix
- Sender records or receiving: copy each failing record's name and value from the sending service, set it at the domain's DNS host, then ask the service to verify again. Hand the owner the exact name and value; then read the record back with a DNS lookup.
- Bounces: find which mail stream sent the bounced addresses (sign-up, invites, alerts, outreach). Stop resending to hard-bounced addresses in that code path, validate addresses where they are collected (syntax and the domain's MX), and move any bulk or outreach stream to its own sending domain so it can't pause product mail.
- Complaints: send that mail only to people who asked for it, add a one-click unsubscribe header and link, and lower its frequency.
- Refused sends: open one failed email's error in the service's logs and fix the cause in the code that sends it.

## Verify
- Records: the domain page reads verified for each record, and for receiving a test message to an address on the domain arrives.
- Rates and failures need new mail to judge: complete the row once the change is live; the next daily read auto-resolves it when the rate is back under the line, and reopens it if not.

## Record
- Complete the row. Record an intervention only when the row's `fix.record` is not null.

## Emails worth sending (the evidence check is "send_idea")
- The row names a step where people left an address and then stopped, with a draft in its steps. First look for the same email in the site's mail code and in the sending service's templates and automations. If it already goes out, dismiss the row and say where.
- Build it where the site sends its other mail, triggered at the time the row names, once per person, only to people who agreed to that kind of mail, with a one-click unsubscribe.
- Rewrite the draft in the site's own voice and language, and fill every [bracket].
- Send it to a test address, show the owner, and wait for a yes before it reaches real people.
