
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="number1drop_banner.png">
  <source media="(prefers-color-scheme: light)" srcset="number1drop_banner_light.png">
  <img alt="Number1Drop Banner" src="number1drop_banner.png">
</picture>

# Number1Drop 🚀

Automatisch deals-platform: haalt RSS-feeds binnen, filtert en scoort de beste aanbiedingen, en pusht deze elke 30 minuten naar je distributiekanalen.

## ⚙️ Workflow

```mermaid
flowchart LR
    A[RSS Feeds] --> B[Filter & Score]
    B --> C[Picks]
    C --> D[Telegram]
    C --> E[Discord]
    C --> F[Google Sheets]
    C --> G[Socials (Twitter, FB, LinkedIn)]
```

- **RSS**: productfeeds (Amazon, Bol, enz.)
- **Filter/Score**: algoritme kiest de beste deals
- **Picks**: selectie van topdeals
- **Distributie**: meerdere kanalen tegelijk

## 🚀 Deploy op Render

1. Push repo (met dit project) naar GitHub.
2. In Render: **New Blueprint** → koppel repo.
3. `render.yaml` wordt automatisch gedetecteerd → je krijgt een **Worker** + **Cron Job**.
4. Voeg **Environment Variables** toe (zie `.env.example` of docs).
5. Deploy → klaar!

## 🔐 Belangrijke ENV-variabelen

- **Core**: `AMAZON_TAG`, `BOL_REF`
- **Telegram**: `TELEGRAM_TOKEN`, `TELEGRAM_CHAT`
- **Discord**: `DISCORD_WEBHOOK`
- **Google Sheets**: `GSHEET_CREDENTIALS`, `GSHEET_SHEET_ID`
- Optioneel: Email (SMTP), WordPress, Twitter/X, Facebook Page, LinkedIn

## 📊 Logs & Debugging

- Render Dashboard → Service → **Logs**
- Zie je `picks` en output naar Telegram/Discord/Sheets

## 📌 Features

- Elke 30 minuten automatisch draaien
- Dedupe met SQLite (persistente storage op Render)
- Meerdere kanalen tegelijk
- Strikte of losse filters (config varianten)

---

© 2025 Number1Drop
