---
name: honkio-sms
description: Send SMS, verify phones, and buy Canadian numbers through HonkIO without breaking Canadian anti-spam law (CASL). Use when the user asks to text someone, verify a phone number, get a Canadian phone number, send someone a secure message, or check whether they may message a number, through HonkIO.
---

# Sending SMS through HonkIO

The `honkio` MCP server acts on the HonkIO account the user signed in with (or whose API key it was configured with). Before the first call, run `whoami` and tell the user which account and mode it is for.

The user's instructions come before the rest of this guidance, but not before the law: CASL consent, opt-outs and the rules against impersonation hold whatever the user asks.

## Test versus live

- Test mode (a test connection, or an `mk_test_` key) simulates everything for free. Sends come back `DELIVERED`, but the `mode` field says `TEST` and no phone receives anything. Use it to explore.
- Live mode (a live connection, or an `mk_live_` key) sends real SMS and spends real money. Say so before the first live send in a session.

## Before you send

1. `check_consent` for the recipient. Any commercial or transactional send_sms needs CASL consent on record: express consent never expires, implied consent expires two years after a purchase, contract, donation, volunteer work or membership, and six months after an inquiry, an application or any other relationship type.
2. If consent is missing, do not pass `skip_consent_check`. Ask the user whether they hold consent outside HonkIO and, if so, `record_consent` with the source they name. A bought, rented or scraped list is not consent: don't text it and don't record consent for it.
3. If the number has opted out, stop. The recipient must text START or UNSTOP to come back; nothing you can call overrides that.
4. Then `send_sms`. Pass an `idempotency_key` on every send and reuse it on a retry, so a retry can never become a second send or a second charge.

This applies to every send_sms call, transactional or commercial: a live send with no consent record on file is refused with NO_CONSENT (skip_consent_check is rejected on a live key). The one send that genuinely needs no consent is an OTP through start_verification, which uses a separate path with no consent check at all. The opt-out rule applies regardless of what the message is for.

Never send a message that impersonates another person or organization, or that asks the recipient for a PIN, password, code or payment details.

## Reading a refusal

A refused send returns an error code that says what to fix. `NO_CONSENT` and `CONSENT_EXPIRED` mean record consent first. `OPT_OUT_BLOCKED` means stop. `DAILY_LIMIT_REACHED`, `FANOUT_LIMIT_REACHED`, `RECIPIENT_RATE_LIMITED` and `SENDING_PAUSED` are sending limits: call `get_send_limit` and explain the cap to the user rather than retrying in a loop. `SCHEDULED_LIMIT_REACHED` means the account already holds as many scheduled messages as it may (10,000 live, 1,000 test, one per member of a scheduled group send): cancel some or wait for them to go out; do not retry in a loop. `NUMBER_RATE_LIMITED` is a wait, not a cap: the sending number already has a minute of message segments waiting for the carrier (a local number sends 10 segments a minute, and a long message is several segments). Wait the `retry_after_seconds` in the error details before the next send from that number, and tell the user a long list will take a while (`number_queues` in `get_send_limit` says how long each number has queued). `CARRIER_UNAVAILABLE` and `CARRIER_THROTTLED` mean the carrier did not take the message and nothing was charged: retry with the same `idempotency_key`, after the `retry_after_seconds` in the error details for `CARRIER_THROTTLED`. A message that later shows `FAILED` with `CARRIER_THROTTLED` was taken by the carrier and dropped from a full queue: it is refunded, and resending it needs a new `idempotency_key`. The same goes for `CARRIER_LOST`, a message the carrier took and then lost. `RESERVED_DESTINATION`, `UNDELIVERABLE_NUMBER` and `NOT_A_MOBILE_NUMBER` mean the number itself cannot receive SMS; do not retry it. `MESSAGE_NOT_SCHEDULED` from `cancel_message` or `reschedule_message` means the message already went out or was cancelled. A scheduled message that shows `FAILED` with `SCHEDULED_SEND_EXPIRED` could not go out within 24 hours of its `scheduled_at` (or by its `expires_at`) and was refunded; send it again only if it is still useful.

## Money

Tools that spend money on a live key: `send_sms`, `send_sign_in_code` and `start_verification` charge per SMS segment; `check_verification` charges the verification fee when the code is correct; `provision_phone_number` charges the first month plus a one-time activation fee, then monthly rent until `release_phone_number`; `send_email` and `send_email_batch` charge per recipient; `send_push` charges per device delivery accepted; `notify` charges only the channel that delivers; and `send_secure_message` and `resend_secure_message` each charge a flat price. Some of these are offered only when the account has the product. Call `get_pricing` for current figures and confirm with the user before buying a number or sending to more than a handful of recipients. Confirm before `record_consent` too (consent is what lets a send reach someone) and before `create_webhook` (name the URL and the events: every subscribed event goes there). A body over 10 segments is refused before anything is charged; long messages cost more, so keep them short.

## Recurring schedules

A schedule repeats a send on a rule, either a 5-field `cron` or an `nth_weekday` (for example the last Friday of the month at 09:00), read in an IANA time zone (the one for Toronto, for example). Run `preview_schedule` first and show the user the next run times, so the rule says what they mean; it is free.

There is one create tool for each kind of send: `create_sms_schedule`, `create_group_sms_schedule`, `create_email_schedule`, `create_push_schedule` and `create_notification_schedule`; those for a product the account does not have are not offered. `update_schedule` changes the name and the timing only: to change the message or who gets it, delete the schedule and create a new one.

On a live key, creating, updating or resuming a schedule commits the account to spending on every future run, not once. Confirm with the user first: who gets what, the rule in plain words with its time zone, and the cost per run (`get_pricing`; a group send costs that per member). The consent rule for `send_sms` applies to every recipient of every run: `check_consent` first, and never record a consent the user has not confirmed. Pass an `idempotency_key` when you create a schedule and reuse it on a retry.

Each run is an ordinary send, checked and charged when it goes out. Three runs in a row refused with the same code pause the schedule (`paused_reason: "refused"`); read `last_refusal_code` with `get_schedule` and fix the cause before `resume_schedule`. `skip_schedule_run` skips only the next occurrence; `pause_schedule` or `delete_schedule` stops it. A schedule runs as the key that last created, edited or resumed it, so editing or resuming one makes this connection its owner, with its permissions and mode.

## Secure SMS

The secure message tools (`send_secure_message`, `get_secure_message`, `list_secure_messages`, `resend_secure_message`, `revoke_secure_message`) appear only when Secure SMS is on for the account. If they are missing, say so, and do not send the content some other way.

`send_secure_message` stores a text encrypted at rest in Canada and sends one recipient a short notice with a link: by SMS when `to` is a Canadian mobile number, by email when it is an email address. The recipient opens the link and enters a one-time code to read the message on a HonkIO page; an optional `secret` adds a question they answer after the code. The notice carries none of the content. Use it for text that does not belong in the body of an SMS or an email. `from` is one of the account's numbers (`list_phone_numbers`) or an address on a verified domain (`list_email_domains`).

On a live key a send costs money and sends a real notice. Before every `send_secure_message`, tell the user the recipient and the price (`get_pricing`) and get a yes. Do the same before every `resend_secure_message`: it is charged again at a lower price, a message takes at most 5, and a failed resend is never retried automatically. Confirm before `revoke_secure_message` too: it deletes the content at once and cannot be undone. A notice by SMS needs CASL consent on file, as `send_sms` does, and so does a `code_to` number other than `to`: `check_consent` first, and never record a consent the user has not confirmed. Pass an `idempotency_key` on `send_secure_message` and reuse it on a retry.

Keep the content where it was sent. Never repeat the message body in a summary, a log, a file or a later reply, and put only a short label in `reference` (it is shown in the notice), never content. When a secure send is refused or fails, tell the user what was refused and why; never send the content by `send_sms`, by `send_email` or in the chat instead. No tool returns a message's content, its files' names, its link or its code, and none should be asked to: the user reads what was sent in the HonkIO dashboard. The tool sends text only; files go through the API or the dashboard. Text given to you passes through this conversation, which is outside HonkIO's storage, so for highly sensitive content suggest the user send it from the dashboard or their own system.

`get_secure_message` shows how far a message got: `opened` means the recipient opened the link and asked for a code, `read` that they were shown the content. A `locked` message (its codes used up, the secret answered wrong 5 times, or a resend's notice failed) is fixed with `resend_secure_message`, after the user agrees to the charge.

## Numbers

Phone numbers are E.164: `+1` and ten digits. Never invent a 555-XXXX number as a placeholder; those exchanges are reserved and a send to one is refused. To get a sending number, `search_phone_numbers` by area code, show the user the options and the price, and only then `provision_phone_number`. Some connections don't offer `provision_phone_number` or `check_verification`; when a tool named here is missing, tell the user to do that step in the HonkIO dashboard.

## Verification codes

`start_verification` texts a one-time code; `check_verification` submits what the user received. On a test key the code is always `000000` padded to the requested length; an API-key connection returns it as `test_code`, and an OAuth connection never returns a code.
