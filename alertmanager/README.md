# Alertmanager

Example routing config: **`alertmanager.yml.example`**.

- **Default receiver** — all alerts unless matched by a child route.
- **Critical route** — shorter `repeat_interval` (4h).
- **Warning route** — standard repeat (12h).
- **Inhibit rules** — suppress warning duplicates when a critical alert with the same `alertname` + `instance` is firing.

Replace `${TELEGRAM_BOT_TOKEN}` and `${TELEGRAM_CHAT_ID}` with your secret manager or Compose env interpolation. Never commit real tokens.
