# SAHI Trade Guardian frontend

React + Vite trader-facing dashboard for prioritized risk alerts, live positions, P&L, order activity, discipline prompts, and locally saved stop/target alert thresholds. The app does not place or alter broker orders.

## Local setup

1. Start the [backend](../backend/README.md).
2. Run `npm install`, then `npm run dev`.
3. To use a non-default backend URL, set `VITE_API_URL` in a local `.env` file.

When the backend is not configured, the dashboard shows sample preview data. Preview data is illustrative and is not market information. Stop and target levels are app alerts, not exchange orders.
