# n8n Telegram + Claude Bot

A Telegram chatbot built in n8n. Messages sent to the bot are answered by Claude, with a system prompt that keeps replies short and plain-text.

![Workflow](workflow.png)

## How it works

1. **Telegram Trigger** receives each incoming message through a webhook.
2. **Message a model** (Anthropic Claude) sends the text to Claude with a system prompt.
3. **Send a text message** returns Claude's reply to the same Telegram chat.
4. **Append row in sheet** logs every conversation (time, chat ID, user, question, answer) to Google Sheets.
5. If the Claude API fails, an error branch sends the user a friendly fallback message.

## Stack

- n8n, self-hosted with Docker
- Anthropic Claude API
- Telegram Bot API
- Google Sheets API (service account)
- ngrok, to expose the local n8n webhook over HTTPS

## Setup

1. Run n8n in Docker and expose it over HTTPS (for example with ngrok). Set the `WEBHOOK_URL` environment variable to your public address.
2. In n8n, import `workflow.json`.
3. Create three credentials in n8n: a Telegram bot token (from @BotFather), an Anthropic API key, and a Google Service Account (see below). Credentials are not included in this repo.
4. Assign the credentials to the nodes and publish the workflow.
5. Message your bot.

## Google Sheets logging (service account)

Each conversation is appended to a Google Sheet with the columns Time, Chat ID, User, Question and Answer.

The workflow signs in with a Google **service account**, so the login never expires. (OAuth tokens for apps in "Testing" mode expire after 7 days.)

1. In Google Cloud, enable the Google Sheets API and create a service account with a JSON key.
2. Share the sheet with the service account's email address (Editor).
3. In n8n, create a "Google Service Account API" credential and select it in the "Append row in sheet" node.

Never commit the JSON key to this repository.

## Notes

- A Telegram bot can only have one active webhook, so test runs and a published workflow cannot listen at the same time.
- Planned next: deployment to a VPS with a fixed domain, so ngrok is no longer needed.