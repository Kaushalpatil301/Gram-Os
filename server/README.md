# GramOS Server

Express 5 + MongoDB (Mongoose) + Socket.IO backend for **GramOS**.

## Entrypoints & Scripts
- `npm run dev` / `npm start` — Main REST API + Socket.IO server (`src/index.js` on port `8000`)
- `npm run chatbot` — Standalone multilingual AgriBot/Dialogflow/Gemini server (`server.js`)
- `npm run pay` / `npm run transactions` — Payment and transaction service utilities (`pay.js`, `transactions.js`)

## Key Modules
- `src/routes/` & `src/controllers/` — Auth, products, inventory, market intelligence, marketplace (Razorpay), jobs, loans, and profiles
- `src/utils/` — `pricePredictor.js`, `forecasting.js`, `marketIntelligence.js`, `cloudinary.js`, `mail.js`
- `data/` — Agricultural produce catalog and crop datasets
