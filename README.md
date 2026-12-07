# GramOS

Role-based agritech marketplace with QR supply-chain traceability, live Socket.IO updates, Razorpay payments, and a multilingual voice/text advisory assistant (**GramBot**).

**Stack:** React 19 · Vite · Tailwind CSS · Node.js · Express 5 · MongoDB · Mongoose · Socket.IO · Razorpay · Cloudinary · Twilio · Gemini / Groq / Dialogflow · i18next  
**Docs:** [Architecture](docs/architecture.md) · [API Reference](docs/api.md) · [Client Guide](client/README.md) · [Server Guide](server/README.md) · [GitHub About Metadata](.github/ABOUT.md)

---

## Architecture & Flow

```text
React 19 PWA (i18next: bn, en, gu, hi, mr, ta, te | QR Scanner & Generator)
  ├──▶ REST API (/api/v1/*) ──▶ Express 5 (JWT Auth + Multer/Cloudinary)
  │                               ├──▶ MongoDB / Mongoose (User, Product, Profile, Job, Loan, Villager)
  │                               ├──▶ Market & Price Engine (CSV/JSON datasets + predictors)
  │                               └──▶ Razorpay Orders + HMAC-SHA256 Signature Verification
  ├──▶ WebSockets ◀───────────▶ Socket.IO Server (attached to HTTP server in src/index.js)
  │                               ▲
  │                               └── Twilio Voice Webhooks (/voice -> /voice/process -> twilio_speech)
  └──▶ AI Advisories ──────────▶ Groq Vision (client) + Gemini / Dialogflow Chatbot (server/server.js)
```

- **Role-Segmented Workspaces:** Enforces role boundaries via `ProtectedRoute` (`farmer`, `retailer`, `consumer`, `villager`) and JWT middleware (`verifyJWT`).
- **QR Supply-Chain Traceability:** Generates batch QR tags (`qrcode.react`) and scans batches (`html5-qrcode`, `qr-scanner`) routed to `/track/:batchId` and `/product/:id`.
- **Voice-to-UI Bridge:** Twilio `/voice/process` webhooks emit `twilio_speech` over Socket.IO to connected clients and hold open up to `12s` for bot replies.

---

## Key Engineering Decisions & Trade-offs

- **Socket.IO Shared HTTP Server vs. Separate WebSocket Service:** Attaching `io` directly to Express's `httpServer` (`app.set("io", io)`) lets Twilio HTTP webhooks push speech events straight to active frontend sessions without extra message brokers. Scaling horizontally later would require adding a Socket.IO Redis adapter.
- **Server-Side Razorpay HMAC Verification:** Order amounts are converted to paise on the server and verified via `crypto.createHmac("sha256", RAZORPAY_KEY_SECRET)` rather than trusting client payment callbacks.
- **Modular Utility Scripts vs. Monolithic Server:** Dedicated entrypoints (`src/index.js` for the main API + Socket.IO, `server.js` for the Dialogflow/Gemini chatbot) isolate heavy NLP dependencies from core CRUD paths.
- **Remaining Limitations:** `client/src/lib/groq.js` currently initializes `groq-sdk` with `dangerouslyAllowBrowser: true` for rapid prototyping; moving that call behind a backend proxy route is recommended before public production scale.

---

## Quick Start (Local Setup)

### 1. Clone and Configure Environment
```bash
git clone https://github.com/Kaushalpatil301/GramOS.git
cd GramOS
```
Create `server/.env` with `MONGODB_URI`, `CORS_ORIGIN`, `ACCESS_TOKEN_SECRET`, `REFRESH_TOKEN_SECRET`, `CLOUDINARY_*`, and `RAZORPAY_KEY_ID` / `RAZORPAY_KEY_SECRET` (plus optional `VITE_API_BASE_URL` and `VITE_GROQ_API_KEY` in `client/.env`).

### 2. Start Backend API & Socket.IO Server
```bash
cd server
npm install
npm run dev              # Starts Express + Socket.IO on http://localhost:8000
# Optional standalone AgriBot service: npm run chatbot
```

### 3. Start Frontend PWA (New Terminal)
```bash
cd ../client
npm install
npm run dev              # Starts Vite dev server on http://localhost:5173
```

---

## Benchmarks / Verification

- **Frontend Quality Checks:** ESLint configuration (`client/eslint.config.js`) and Vite production bundling (`npm run build`) validate all role dashboards, localization bundles across 7 languages, and PWA assets (`vercel.json`).
- **API & Payment Verification:** Covers authenticated `/api/v1/*` routes (`auth`, `products`, `inventory`, `market`, `marketplace`, `jobs`, `loans`, `profile`, `villager`), Razorpay signature verification, and helper scripts under `server/scripts/`.

```bash
# Verify client lint and production build
cd client
npm run lint
npm run build
```

---

**Author:** Kaushal Patil · [GitHub](https://github.com/Kaushalpatil301) · [kaushalpatil301@gmail.com](mailto:kaushalpatil301@gmail.com) · [MIT License](LICENSE)
