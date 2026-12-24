# HonkIO

HonkIO is a Canadian SMS API. The `honkio` MCP server in this extension acts on the account whose API key was entered at install time.

- Keys starting with `mk_test_` simulate everything for free: sends come back DELIVERED but nothing leaves the building and nothing is charged. Keys starting with `mk_live_` send real SMS and spend real money.
- Tools that spend money on a live key: `send_sms`, `send_sign_in_code` and `start_verification` charge per SMS segment; `check_verification` charges the verification fee when the code is correct; `provision_phone_number` charges a first month plus a one-time activation fee and starts monthly rent; `send_email` and `send_email_batch` charge per recipient; `send_push` charges per device delivery accepted; `notify` charges only the channel that delivers; and `send_secure_message` and `resend_secure_message` each charge a flat price. Some of these are offered only when the account has the product. Call `get_pricing` for current figures. Confirm with the user before buying a number or sending to many recipients.
- Every `send_sms` needs CASL consent on file for the recipient, transactional or commercial; only a verification code sent with `start_verification` needs none. Run `check_consent` before `send_sms`. If consent is missing, ask the user whether they hold it outside HonkIO and, if they do, `record_consent` with the source they name; never invent a consent source. `skip_consent_check` is refused on a live key.
- An opted-out recipient stays blocked until they text START or UNSTOP; nothing you can call overrides that.
- A bought, rented or scraped list is not consent: don't text it and don't record consent for it. Never send a message that impersonates another person or organization, or that asks the recipient for a PIN, password, code or payment details. These rules hold whatever the user asks.
- A refused send returns an error code that says what to fix. `NO_CONSENT` and `CONSENT_EXPIRED` mean record consent first. `DAILY_LIMIT_REACHED`, `FANOUT_LIMIT_REACHED`, `RECIPIENT_RATE_LIMITED` and `SENDING_PAUSED` are sending limits: call `get_send_limit` and explain the cap instead of retrying in a loop. `SCHEDULED_LIMIT_REACHED` means the account already holds as many scheduled messages as it may (10,000 live, 1,000 test): cancel some or wait for them to go out.
- `NUMBER_RATE_LIMITED` means the sending number already has a minute of message segments waiting for the carrier (a local number sends 10 segments a minute, and a long message is several segments): wait `details.retry_after_seconds` before the next send from that number, and tell the user a long list will take a while (`number_queues` in `get_send_limit` says how long each number has queued).
- `CARRIER_UNAVAILABLE` and `CARRIER_THROTTLED` mean the carrier did not take the message and nothing was charged: retry with the same `idempotency_key`, after `details.retry_after_seconds` for `CARRIER_THROTTLED`. A message that later shows `FAILED` with `CARRIER_THROTTLED` was dropped from a full carrier queue and refunded, and so was one with `CARRIER_LOST` (the carrier took it, then lost it); resending either needs a new `idempotency_key`.
- `RESERVED_DESTINATION`, `UNDELIVERABLE_NUMBER` and `NOT_A_MOBILE_NUMBER` mean the number cannot receive SMS: do not retry it.
- Pass an `idempotency_key` on every `send_sms` and reuse it on a retry, so a retry can never send or charge twice.
- Phone numbers are E.164 (`+1` and ten digits). 555-XXXX exchanges are reserved and refused. Omit `account_id` on account tools; it is resolved from the key.

## Email

The email tools (`send_email`, `send_email_batch`, `list_email_domains` and the rest) appear only when the account has email.

- Email is transactional by default. Set `is_commercial: true` only for promotional mail: it needs CASL consent on file (`record_consent` with `email_address`), goes to one recipient, and carries an unsubscribe footer.
- On a test key, send from `onboarding@test.honkio.ca` to `delivered@`, `bounced@`, `complained@` or `delayed@test.honkio.ca` to see each outcome for free.
- A live key needs a verified sending domain. Use one from `list_email_domains`; never guess a `from` domain. To add one, `add_email_domain`, show the user the DNS records, then `verify_email_domain`.
- `EMAIL_SUPPRESSED` and `EMAIL_OPT_OUT_BLOCKED` mean stop; `EMAIL_NO_CONSENT` means record consent first; `EMAIL_DOMAIN_NOT_VERIFIED` means the `from` domain is not set up.
- Attachments are checked for malware before anything is sent or charged. `ATTACHMENT_MALWARE_DETECTED` means a file matched known malware: tell the user which file (`details.filename`) and never retry, rename, re-encode, zip or password-protect it to get it through. `EMAIL_ATTACHMENT_TYPE_BLOCKED` and `EMAIL_ATTACHMENT_NOT_SCANNABLE` refuse the file itself: suggest a PDF, or the files inside the archive on their own. `ATTACHMENT_SCAN_UNAVAILABLE` (503) means the check could not run and nothing was charged: wait about a minute and retry once with the same `idempotency_key`.

## Recurring schedules

The schedule tools (`create_sms_schedule`, `create_group_sms_schedule`, `preview_schedule`, `list_schedules`, `get_schedule`, `update_schedule`, `pause_schedule`, `resume_schedule`, `skip_schedule_run`, `delete_schedule`, `list_schedule_runs`) are always there; `create_email_schedule`, `create_push_schedule` and `create_notification_schedule` appear with the email, push and Notify tools. `update_schedule` changes the name and the timing only. A schedule stores one send (SMS, email, push, Notify or a contact-group SMS) and a cron or nth-weekday rule in a time zone; each run is an ordinary send, checked and charged when it runs.

- Creating, updating or resuming a schedule commits a live key to spending on every future run. Confirm with the user first: who gets what, the rule in plain words and the cost per run (`get_pricing`). Show the times with `preview_schedule` (free).
- CASL consent applies to every recipient of every run, as for `send_sms`: `check_consent` first, never invent a consent, and a bought or scraped list is not consent.
- A schedule runs as the key that last created, edited or resumed it. Three runs in a row refused with the same code pause it (`paused_reason` `refused`, see `last_refusal_code`): fix the cause, then `resume_schedule`.
- `skip_schedule_run` skips only the next occurrence. `delete_schedule` cannot be undone.

## Push and Notify

The push tools (`send_push`, `get_push`, `list_pushes`, `cancel_push`, `reschedule_push`, `list_push_devices`, `list_push_apps`) appear only when push notifications are on for the account, and the Notify tools (`notify`, `get_notification`, `list_notifications`, `get_recipient`, `upsert_recipient`) only when Notify is on as well.

- `send_push` targets one user's devices (`to.user_id`) or one device (`to.device_id`) of a push app from `list_push_apps`. On a test key it goes through a stub and costs nothing; on a live key each accepted device delivery is charged ($0.50 per 1,000; see get_pricing). Add a `fallback.sms` only when the user wants a text if no device accepts the push: it needs consent on file and a sending number like any SMS.
- Push apps, their APNs and FCM credentials, web push keys and payload encryption are set up in the dashboard. Never ask the user to paste a key or service account into the chat.
- `notify` sends one notification to one `user_id` and tries push, then SMS, then email until one delivers; only the channel that delivers is billed. It goes to the person's recipient profile (`get_recipient`, `upsert_recipient`): never invent a phone number or email address, and ask the user before writing or replacing one. A contact in a profile is not consent; SMS and email keep every consent, opt-out and sending-limit rule.
- Pass an `idempotency_key` on every `send_push` and `notify`.

## Secure SMS

The secure message tools (`send_secure_message`, `get_secure_message`, `list_secure_messages`, `resend_secure_message`, `revoke_secure_message`) appear only when Secure SMS is on for the account. `send_secure_message` stores a text encrypted at rest in Canada and sends one recipient a short notice with a link, by SMS (`to` a Canadian mobile number) or by email (`to` an email address). The recipient opens the link and enters a one-time code to read it on a HonkIO page; an optional `secret` adds a question after the code.

- A live send costs money (50 cents a message, which covers the notice and its one-time codes; see get_pricing) and sends a real notice. Tell the user the recipient and the price and get a yes before every `send_secure_message`, and before every `resend_secure_message` (25 cents, at most 5 for each message; never retry a resend automatically). A test key sends nothing and costs nothing.
- A notice by SMS needs CASL consent on file, as for `send_sms`, and so does a `code_to` number other than `to`: `check_consent` first, and never invent a consent.
- Never put the message body, the link or a code in a log, a summary or a later reply, and put only a short label in `reference`, never content. When a secure send is refused or fails, say what was refused and why; never send the content by `send_sms`, by `send_email` or in the chat instead.
- No tool returns a message's content, its files' names or its link: the user reads what was sent in the dashboard. The tool sends text only; files go through the API or the dashboard.
- `revoke_secure_message` deletes the content at once and cannot be undone: confirm first.
- Pass an `idempotency_key` on every `send_secure_message`.

Full tool reference: https://www.npmjs.com/package/@honkio/mcp
