# GramOS Architecture

## 1. Multi-Role Platform & Route Guards

`client/src/App.jsx` enforces role-segregated workspaces using `ProtectedRoute` and `PublicRoute`:
- **Farmer (`/dashboard/farmer`):** Lists produce, manages stock, uploads images to Cloudinary, and runs price prediction and profit analysis.
- **Retailer (`/dashboard/retailer`):** Inspects inventory levels, demand forecasts, waste analysis, and regional market intelligence.
- **Consumer (`/dashboard/consumer`):** Browses marketplace listings, scans/views QR batch history, and completes Razorpay checkout.
- **Worker / Villager (`/dashboard/worker`, `/dashboard/villager`):** Browses open jobs, applies to listings, and accesses government schemes, NPTEL courses, and skill modules.

---

## 2. Real-Time Communication & Voice Pipeline

1. **Socket.IO (`server/src/index.js`):** Attaches a shared `io` instance (`app.set("io", io)`) to the HTTP server alongside Express.
2. **Twilio Voice Bridge (`server/src/app.js`):**
   - `POST /voice` greets callers with TwiML `<Gather>` speech capture (`en-IN`).
   - `POST /voice/process` emits captured `SpeechResult` payloads over Socket.IO (`twilio_speech`) to connected clients and awaits responses for voice playback.
3. **Multilingual Advisory (`server/server.js`, `client/src/lib/groq.js`):** Supports regional crop terminology normalization, voice transcription/translation, and structured produce quality reporting.

---

## 3. Supply-Chain Traceability & Payments

- **QR Batch Traceability:** Farmers and retailers generate batch QR codes tied to product identifiers, enabling consumers to inspect origin and handling metadata at `/track/:batchId` or `/product/:id`.
- **Razorpay Verification (`server/src/controllers/marketplace.controllers.js`):** Orders are created server-side in paise (`amount * 100`) and verified cryptographically with `crypto.createHmac("sha256", RAZORPAY_KEY_SECRET)` over `${razorpay_order_id}|${razorpay_payment_id}`.

---

## 4. Market Intelligence & Inventory Analytics

The backend (`server/src/utils/`) pairs CSV/JSON crop datasets (`server/data/crop_info_dataset.csv`, `crop_yield_dataset.csv`, `produce.json`) with `pricePredictor.js`, `forecasting.js`, and `marketIntelligence.js` to power regional pricing advisories, retailer inventory forecasts, and waste reduction insights.
