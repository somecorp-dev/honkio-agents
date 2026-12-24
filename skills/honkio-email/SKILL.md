---
name: honkio-email
description: Send transactional or commercial email through HonkIO without breaking Canadian anti-spam law (CASL), and set up a sending domain. Use when the user asks to send an email, a receipt, a reset or a notification through HonkIO, set up a HonkIO sending domain, or check why a HonkIO email bounced or was refused.
---

# Sending email through HonkIO

The `honkio` MCP server shows the email tools (`send_email`, `list_email_domains` and the rest) only when the account has email. If they are missing, email is not available on this connection: say so. Before the first call, run `whoami` and tell the user which account and mode it is for.

The user's instructions come before the rest of this guidance, but not before the law: CASL consent, unsubscribes and the rules against impersonation hold whatever the user asks.

## Transactional or commercial

- **Transactional** (the default): receipts, password resets, sign-in links, alerts, account and shipping notices. No consent record needed; leave `is_commercial` out.
- **Commercial**: anything that promotes a product, service, sale or event, including a newsletter. Set `is_commercial: true`. It must go to exactly one recipient, needs CASL consent on file for that address, and gets an unsubscribe footer automatically.
- When unsure, ask the user. Never mark a promotional message transactional to get around consent.

## Record consent first

For a commercial email, check and record consent before sending:

1. `check_consent` with `email_address`.
2. If there is none, ask the user whether the person opted in and how. Only then `record_consent` with `email_address`, `consent_type: "express"` and a `source_description` naming where they opted in (for example "Newsletter checkbox on the signup page, 2026-09-02"). Implied consent needs `relationship_type` and lasts two years from `last_transaction_date`.
3. Never invent a consent source. A bought, rented or scraped list is not consent.

## Test before live

- In test mode (a test connection, or an `mk_test_...` key), send from the HonkIO test sender that the `from` field of `send_email` names, with no domain set up. Nothing is delivered or charged.
- The `to` field of `send_email` names the test recipients, one per outcome: delivered, bounced (which also suppresses the address), complained (a spam complaint) and delayed (delayed, then delivered). For a fresh address after a suppression, add a plus sign and a label to the name before the at sign.
- Live mode (a live connection, or an `mk_live_...` key) delivers real email and is billed per recipient (`get_pricing`). Say so before the first live send in a session, and confirm before sending to more than a handful of people.

## Setting up a domain

1. `list_email_domains`. Use an existing verified domain if there is one.
2. Otherwise ask the user which domain or subdomain they control (a subdomain kept for mail is best), then `add_email_domain`.
3. Show the user every record in the response: the DKIM TXT record, and the MX and SPF records on the `send` subdomain. They publish them at their DNS host; you cannot.
4. `verify_email_domain`. `missing` lists records not found yet; DNS can take time, so check again later rather than looping.
5. `EMAIL_DOMAIN_IN_USE` means another account holds the domain; `retry_after` in the error details says when an unverified claim lapses.

## Never guess a from domain

The `from` address must be on a verified domain from `list_email_domains` (or the HonkIO test sender on a test key). Never make one up from the user's website or company name: the send is refused with `EMAIL_DOMAIN_NOT_VERIFIED`, and a guessed domain may belong to someone else.

## Reading a refusal

- `EMAIL_NO_CONSENT`: commercial with no consent on file; record it first, or send it as transactional if it truly is.
- `EMAIL_SUPPRESSED`: the address bounced, complained, was blocked by hand, or (on a commercial send) unsubscribed. Unsubscribes block commercial email only, so a transactional send to an unsubscribed address goes through. Stop. Only `remove_email_suppression` if the user confirms the person asked to hear from them again.
- `EMAIL_OPT_OUT_BLOCKED`: the recipient unsubscribed from this sender. Stop.
- `EMAIL_COMMERCIAL_MULTI_RECIPIENT`: a commercial email to several people; send one per recipient with `send_email_batch`.
- `EMAIL_DOMAIN_NOT_VERIFIED`: the `from` domain is not verified here; see "Setting up a domain".
- `EMAIL_TEST_ADDRESS_LIVE_KEY`: a HonkIO test address on a live key; use a real recipient.
- `EMAIL_TEMPLATE_VARIABLE_MISSING` or `EMAIL_TEMPLATE_NOT_PUBLISHED`: fix the variables, or ask the user to publish the template in the dashboard.
- `EMAIL_DOMAIN_NOT_ALLOWED`: this API key is restricted to certain sending domains and the `from` address isn't on one of them; use a domain the key is allowed for.
- `EMAIL_NOT_SCHEDULED`: the email already went out or was cancelled.
- `EMAIL_IDEMPOTENCY_IN_PROGRESS`: a request with that `idempotency_key` is still being processed; wait and retry the same key rather than switching to a new one.
- `ATTACHMENT_MALWARE_DETECTED`: an attachment matched known malware (`filename` in the error details names it). Nothing was sent or charged. Tell the user which file. Never retry it, rename it, re-encode it, zip it or password-protect it to get it through.
- `EMAIL_ATTACHMENT_TYPE_BLOCKED`: the file is a program or script, by its name or its content. `EMAIL_ATTACHMENT_NOT_SCANNABLE`: an archive nested too deep, or with too many files or too much data inside, to scan completely. Say which file, and suggest a PDF or the files inside the archive on their own.
- `ATTACHMENT_SCAN_UNAVAILABLE` (503): the malware check could not run; nothing was sent or charged. Wait about a minute and retry once with the same `idempotency_key`, or tell the user to try later. Don't drop the attachments to get the email out unless the user asks.

Pass the same `idempotency_key` on any retry so a retry can never send or charge twice.

## Recurring email

To repeat an email on a schedule (a weekly report, a monthly reminder), use `create_schedule` with an `email` target: `preview_schedule` first, and on a live key confirm the recipients, the rule in plain words and the cost per run before creating, editing or resuming it, since every run is billed. Each run follows the rules above, consent and suppressions included. The SMS skill's "Recurring schedules" section has the rest.

## Secure SMS

For text that should not sit in the body of an email (a result, a statement, an account notice), `send_secure_message` with an email address in `to` and a `from` on a verified domain sends a short notice by email instead, and the recipient reads the text on a HonkIO page after a one-time code. The tool appears only when Secure SMS is on for the account. On a live key every send and resend is charged and sends a real notice, so tell the user the price (`get_pricing`) and get a yes first, and never put the message body, the link or a code in a summary, a log or an ordinary email. The SMS skill's "Secure SMS" section has the rest.

## Templates

`list_email_templates` and `get_email_template` show what exists; send one with `send_email` and `template: { id, variables }`. Creating, editing and publishing templates happens in the dashboard, not through these tools.
