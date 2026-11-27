# WAPI — Wolvesville API Dashboard (Vercel Edition)

Original serverless edition of the **Wolvesville API Dashboard** deployed on Vercel with Serverless Functions and Upstash/Vercel KV.

- **Newer v3 VPS Edition (Active):** [pingggch/wolvesville-api-vps](https://github.com/pingggch/wolvesville-api-vps)
- **Live Demo (v3 VPS):** [https://wapi.pingkung.xyz](https://wapi.pingkung.xyz)

<!-- TODO: Add screenshots -->

---

## About This Version (Vercel Serverless)

This repository preserves the **Vercel Serverless** architecture (`api/index.js`, `vercel.json`) before migrating to a dedicated Linux VPS in [wolvesville-api-vps](https://github.com/pingggch/wolvesville-api-vps).

### Key Features
- Serverless API proxy for `api.wolvesville.com` using user-supplied Wolvesville Bot API keys
- Player profile search, clan info/ledger/votes, and automated quest queue scheduling
- Request analytics across minute, hourly, daily, monthly, and yearly ranges backed by Vercel KV (`@vercel/kv`)

### Tech Stack
- **Backend:** Vercel Serverless Functions (Node.js), `@vercel/kv`
- **Frontend:** Vanilla HTML5, CSS3 (`styles.css`), Vanilla JavaScript (`script.js`)
