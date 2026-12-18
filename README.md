# Facebook Messenger Real Estate Lead-Gen AI Agent (Dhaka)

An n8n workflow that answers Facebook Messenger leads for a Dhaka real estate page. The AI assistant replies in Banglish, Bangla or English (it mirrors the lead), qualifies each lead on budget, location, timeline and purpose, books a site visit in Google Calendar for hot leads, and alerts the broker by Gmail and Telegram.

## What's in this repo

| Path | What it is |
| --- | --- |
| `workflow/messenger-real-estate-lead-agent.json` | n8n workflow export (secrets removed) |
| `docs/privacy-policy/index.html` | Privacy policy page for the Meta app (has a `#data-deletion` section) |

## How it works

1. **Messenger Verify (GET)** answers Meta's webhook verification (`hub.verify_token` / `hub.challenge`).
2. **Messenger Events (POST)** replies `EVENT_RECEIVED` right away, then **Parse Messenger Event** turns the payload into one item per real text message (echoes, delivery/read receipts and reactions are skipped).
3. **Skip Repeated Deliveries** drops duplicate webhook deliveries by message id.
4. **Typing Indicator** shows "typing…" to the lead.
5. **AI Agent** (Nemotron 3.5 Lightning via an OpenAI-compatible API, Redis chat memory keyed `messenger_<PSID>`, structured output parser with auto-fix) writes the reply and qualification fields. If it fails, **Fallback Reply** sends a polite retry message.
6. **Send Messenger Reply** posts to `https://graph.facebook.com/v26.0/me/messages`.
7. **Is Lead Qualified?** (qualified and timeline ≤ 3 months) → **Book Once Per Lead** → **Book Google Calendar** (tomorrow 11:00) → **Notify Broker (Gmail / Telegram)**. Others are tagged `nurture`.

## Setup

1. In n8n: **Workflows → Import from file** and pick `workflow/messenger-real-estate-lead-agent.json`.
2. Create these credentials and select them on the nodes (all credential ids in the export are `REPLACE_ME`):
   - **Header/Bearer Auth** with your Facebook **Page access token** → *Send Messenger Reply*, *Typing Indicator*
   - **OpenAI API** (OpenAI-compatible endpoint serving `nvidia/nemotron-3.5-lightning-30b-a3b`, or swap the model) → *Nemotron 3.5 Lightning*
   - **Redis** → *Redis Chat Memory*
   - **Google Calendar OAuth2** → *Book Google Calendar* (then pick your calendar instead of `YOUR_CALENDAR_ID`)
   - **Gmail OAuth2** → *Notify Broker (Gmail)*; set `sendTo` instead of `BROKER_EMAIL_PLACEHOLDER`
   - **Telegram API** → *Notify Broker (Telegram)*; set `chatId` instead of `BROKER_TELEGRAM_CHAT_ID` (the broker must `/start` the bot first)
3. In **Verify Token Matches?** replace `YOUR_VERIFY_TOKEN` with a long random string.
4. Activate the workflow. The webhook URL is `https://<your-n8n-host>/webhook/real-estate` (GET and POST on the same path).
5. In the Meta developer app → Messenger → Webhooks: set the callback URL above, the same verify token, and subscribe the Page to `messages` and `messaging_postbacks`.
6. Host `docs/privacy-policy/index.html` (e.g. GitHub Pages) and put its URL in the Meta app's **Privacy Policy URL**, and `…/#data-deletion` as the **Data Deletion Instructions URL**. Fill in the business address, contact email and phone placeholders first.

## Security notes

- Never put tokens in sticky notes, node parameters or this repo. Keep them in n8n credentials only.
- A Page access token was once stored in a sticky note in the live workflow. It has been removed, but that token should be rotated in Meta if it hasn't been already.

## Known gaps

- The privacy policy promises deletion on "DELETE MY DATA" within 30 days, Redis memory kept ≤ 90 days and leads ≤ 12 months. The workflow does not enforce these yet (e.g. set a Redis TTL and add a delete-request branch).
- The site visit is always booked for tomorrow 11:00 AM; the broker should confirm the real time with the lead.
