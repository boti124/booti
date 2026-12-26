Eliot Bot — Referral username support + reconnect guard

Referral Bot changes:
- Accepts a plain bot username such as @amir_bot or amir_bot.
- Also accepts t.me / telegram.me links with or without a start parameter.
- For a link with ?start=PAYLOAD, starts the bot using Telegram's StartBotRequest.
- For a username/link without a start parameter, sends /start to the bot; Telegram's MTProto StartBotRequest rejects an empty start_param.
- Applies to both the group Referral panel and the owner/remote Referral panel.
- Button extraction and subsequent button selection continue to use the selected bot username.

Reconnect changes retained:
- Serializes worker startup per session to prevent competing reconnect attempts.
- Reports whether a worker actually became connected/managed.
- Cleans up a partial managed entry if worker startup fails.

OTP notice behavior:
- OTP detection only sends a redacted alert to the configured remote owner.
- The OTP value is not forwarded, stored, logged, or used for an automated sign-in.
- Deleting or forwarding a message should not be assumed to revoke an OTP; follow Telegram's official account-security controls.

Validation performed:
- python -m py_compile eliot_bot.py passed.
- Parser checks passed for @amir_bot, amir_bot, t.me/amir_bot, and t.me/amir_bot?start=ABC123.
- No live Telegram runtime test was performed.

Keep session files, API credentials, and bot tokens private. Use automation only with accounts and bot interactions you are authorized to operate and in compliance with Telegram and the target bot's rules.
