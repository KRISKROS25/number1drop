
# 🔑 ENV Guide – Number1Drop

Invulhandleiding voor alle vereiste environment variabelen.

## ⚙️ Core
- `AMAZON_TAG` → jouw Amazon Associates Tracking ID (bijv. `number1drop-21`). Te vinden in Amazon Associates dashboard.
- `BOL_REF` → jouw Bol.com Partnerprogramma site-id/ref-id. Te vinden in Bol.com partnerprogramma.

## 📲 Telegram
- `TELEGRAM_TOKEN` → Bot token van BotFather (in Telegram: zoek BotFather → `/newbot`).
- `TELEGRAM_CHAT` → `@kanaalnaam` of chat-id (op te halen via [get_id_bot](https://t.me/get_id_bot)).

## 🎮 Discord
- `DISCORD_WEBHOOK` → Maak webhook in Discord server (Server instellingen → Integraties → Webhooks).

## 📊 Google Sheets
- `GSHEET_CREDENTIALS` → Service Account JSON van Google Cloud.
  - Deel je Sheet met het service-account e-mailadres.
  - Voor GitHub Actions: gebruik base64 van JSON.
- `GSHEET_SHEET_ID` → Het ID uit de Google Sheets URL.

## ✉️ Email (optioneel)
- `SMTP_HOST` → SMTP server (bijv. `smtp.gmail.com`).
- `SMTP_PORT` → meestal 587.
- `SMTP_USER` → e-mailadres of gebruikersnaam.
- `SMTP_PASS` → App password (bij Gmail: Beveiliging → App-wachtwoorden).
- `NEWSLETTER_TO` → ontvanger e-mail.

## 🌐 WordPress (optioneel)
- `WP_USER` → WordPress gebruikersnaam.
- `WP_APP_PASS` → App Password (Profiel → App Passwords → Nieuw).

## 🐦 Twitter/X (optioneel)
- `TWITTER_ACCESS_TOKEN` → OAuth 2.0 token met `tweet.write` scope. Verkrijgbaar via Twitter Developer portal.

## 📘 Facebook Page (optioneel)
- `FB_PAGE_ID` → ID van je Facebook Page.
- `FB_PAGE_TOKEN` → Page Access Token met `pages_manage_posts` scope. Verkrijgbaar via Meta Graph API Explorer.

## 💼 LinkedIn (optioneel)
- `LI_AUTHOR_URN` → `urn:li:person:xxxx` of `urn:li:organization:xxxx`.
- `LI_ACCESS_TOKEN` → OAuth2 access token met scope `w_member_social`.

## ☁️ AWS S3 (optioneel, voor GitHub Actions)
- `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`, `AWS_REGION` → IAM-user credentials uit AWS Console.
- `AWS_S3_BUCKET` → bucket naam.
