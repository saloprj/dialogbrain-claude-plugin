---
name: connect-channel
description: Connect a messaging channel (WhatsApp, Telegram, a Telegram bot, email, Instagram, Facebook, LINE, Avito, a phone number…) to the DialogBrain workspace. Connects what needs no sign-in itself and gives the exact link for channels that need a QR scan or a browser sign-in. Use whenever someone asks to connect, add, link or hook up a channel or account.
---

# Connect a channel

One tool decides: `channels.connect`.

## Steps

1. **Ask the catalogue** if unsure of the channel id: `channels.connect`
   with no arguments returns every channel with its connect mode and link.
   Match the person's words to an id: `"whatsapp"`, `"telegram"` for a
   personal or business account, `"telegram_bot"` for a bot, `"email"`,
   `"instagram"`, `"facebook"`, `"line"`, `"avito"`, `"twilio_voice"`…
2. **Call `channels.connect` with just `channel`.**
   - Mode `"credentials"` → the result lists the fields. Ask the person for
     exactly those (say which are secret), then call `channels.connect`
     again with `channel`, `credentials` and a `display_name`. Email means
     IMAP/SMTP with an APP password — say so; the provider refuses a normal
     account password. The person must also give the IMAP and SMTP hosts
     (well known for major providers; ask otherwise). Ask which mailbox it
     is FIRST: when the answer has `google_sign_in`, a Gmail or Google
     Workspace mailbox is connected with that link (one Google sign-in), and
     you ask for no password at all.
   - **You answer the person in a messenger chat** (a bot, a client's
     panel bot, any chat outside the DialogBrain app: they have no
     DialogBrain login) and the channel is
     WhatsApp, Telegram or Viber → do not send `connect_url`; call
     `channels.connect_session.start`
     (`channel`, `method`) and give them its `page_url`, as it is, on a
     line of its own. The page draws the code, keeps it current and takes
     whatever has to be typed; it works for 30 minutes. Then poll
     `channels.connect_session.get` until `connected`. Pick the method by
     where they read you: a code is scanned from ANOTHER screen, so for a
     person on the phone that holds the account start with
     `method: "pairing_code"` (WhatsApp) or `"phone"` (Telegram).
   - **WhatsApp Business** (`"whatsapp_business"`, a business API number, not
     the WhatsApp app on a phone): the person connects it in one sign-in at
     Meta. Give the `connect_url` and the line in `what_the_person_does`.
     Never ask for an access token, a phone number id, an account id or an
     app secret, unless they say they run their own Meta app.
     In a messenger chat (no DialogBrain login) and when the answer has
     `without_login`: call
     `channels.connect_session.start(channel: "whatsapp_business")` and give
     its `page_url` instead. That page has the same Meta button, needs no
     login and works for an hour; there is no code to show. Then poll
     `channels.connect_session.get` until `connected`.
   - Otherwise, if the answer has `needs_person` true → this is not an
     error: the channel is connected by the person, not by the tool. Paste
     the `connect_url` as-is and say the one line in
     `what_the_person_does`. Do not describe where the button is in
     settings; the link opens the dialog directly. That link needs a
     DialogBrain login.
   - Error `"billing_required"` → give the `billing_url` from the error's
     data (it is also in the text); nothing works until that is done.
   - Error `"permission_denied"` → the person is a viewer, or the call has no
     signed-in person behind it; a workspace owner or admin has to do this.
3. **Confirm it took**: `channels.get_profile` (`channel_account_id`) for the
   new account, or `search.threads` (`query`, `since`) once a first message
   arrives.
4. **Then route it**: a connected channel with no agent is just an inbox.
   Offer the `create-agent` skill.

## Do not

- Never ask for or relay a WhatsApp, Telegram, Instagram or Google password.
  Those channels are interactive on purpose: the sign-in must not travel
  through a chat. Give the link.
- Never ask a person to send you their phone number, a sign-in code or a
  two-step password in the chat, and never pass on one they sent anyway:
  Telegram cancels a sign-in code that was typed into a Telegram chat, and
  the chat keeps it. They are typed on the `page_url` page only.
- Never draw the `qr` string yourself or send it as text. It changes every
  20-30 seconds; the page shows the current one.
- Never say "I connected it" when `needs_person` is true. The person does
  the connecting; you gave the link.
- Google Docs, Sheets, Slides and Drive, Microsoft 365, Notion and the like
  are integrations, not channels: call `integrations.list` and give the
  person the `connect_url` of the entry under `available`.
- Error `"channel_unavailable"` → that channel cannot be connected right
  now. Say so in the tool's words and offer another channel; send no link.
- A website widget is not a channel to connect: use the
  `setup-livechat-widget` skill.
