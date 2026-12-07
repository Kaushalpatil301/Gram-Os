# GramOS

**GramOS** is a full-stack, role-based agritech marketplace and rural supply-chain platform. It connects farmers, retailers, consumers, and rural workers with QR-backed produce traceability, real-time Socket.IO updates, Razorpay checkout verification, regional market intelligence, and a multilingual voice/text advisory assistant (**GramBot**).

---

## Key Capabilities

- **Role-Based Dashboards & RBAC:** Dedicated workflows and protected routes for `farmer`, `retailer`, `consumer`, and `villager` (worker) accounts backed by JWT authentication.
- **QR Supply-Chain Traceability:** Generates and scans batch QR codes (`qrcode.react`, `html5-qrcode`, `qr-scanner`) linking produce batches from farm harvest through retail and consumer verification (`/track/:batchId`).
- **Real-Time Pricing & Voice Bridge:** Uses Socket.IO (`server/src/index.js`) for live event updates and bridges Twilio voice interactions (`POST /voice`, `POST /voice/process`) directly to connected clients.
- **Razorpay Payment Integration:** Implements server-side order creation (`POST /api/v1/marketplace/create-order`) and HMAC-SHA256 signature verification (`POST /api/v1/marketplace/verify-payment`).
- **Multilingual AI Advisory & Market Intelligence:** Combines i18next localization (`en`, `hi`, `mr`, `bn`, `gu`, `ta`, `te`), crop image analysis (`groq-sdk`), conversational/voice assistance (`@google/generative-ai`, Dialogflow), and produce price/yield intelligence (`server/src/utils/pricePredictor.js`, `forecasting.js`, `marketIntelligence.js`).

---

## Architecture Overview

```mermaid
flowchart LR
    UI["Client PWA (React 19 + Vite + i18next)"] -->|REST API / JWT| API["Express 5 API (server/src/app.js)"]
    UI <-->|WebSockets| WS["Socket.IO Server (server/src/index.js)"]
    API --> DB[("MongoDB (Mongoose)")]
    API --> CLOUD["Cloudinary Media Storage"]
    API --> RZP["Razorpay Orders & HMAC Verification"]
    TW["Twilio Voice Webhooks"] -->|Speech Gather| API
    UI & API <--> AI["LLM & Voice Services (Gemini / Groq / Dialogflow)"]
```

---

## Repository Structure

```text
Gram-Os/
├── client/                 # React 19 + Vite PWA frontend (role dashboards, QR tools, i18n)
│   ├── public/locales/     # Translations (bn, en, gu, hi, mr, ta, te)
│   ├── src/
│   │   ├── auth/           # Authentication UI and helpers
│   │   ├── cnn/            # Crop inspection view
│   │   ├── consumer/       # Consumer marketplace and product tracking views
│   │   ├── farmer/         # Farmer inventory, produce listing, and analytics views
│   │   ├── phone/          # Interactive voice/phone simulation interface
│   │   ├── product/        # Shared product & batch traceability views (/track/:batchId)
│   │   ├── retailer/       # Retailer procurement and forecasting views
│   │   ├── worker/         # Rural jobs, schemes, and skill modules view
│   │   ├── contexts/       # Socket.IO and profile/produce React contexts
│   │   └── lib/            # API, Groq Vision, Razorpay, geolocation, and voice helpers
├── server/                 # Express 5 + Mongoose + Socket.IO backend
│   ├── data/               # Agricultural crop info, yield datasets, and produce catalog
│   ├── src/
│   │   ├── controllers/    # Auth, inventory, job, loan, market, marketplace, product, profile
│   │   ├── db/             # MongoDB connection setup
│   │   ├── middlewares/    # JWT verification and request guards
│   │   ├── models/         # Mongoose schemas (User, Product, Profile, Job, Loan, Villager)
│   │   ├── routes/         # Versioned /api/v1/* Express routers
│   │   └── utils/          # Price prediction, forecasting, market intelligence, Cloudinary, mail
│   ├── pay.js              # Standalone payment utility entrypoint
│   ├── server.js           # Standalone multilingual AgriBot/Dialogflow/Gemini server
│   └── transactions.js     # Transaction inspection utility
├── docs/                   # Architecture guide and REST API reference
├── vercel.json             # Vercel SPA rewrite configuration
├── CONTRIBUTING.md
└── LICENSE
```

---

## Tech Stack

- **Frontend:** React 19, Vite, Tailwind CSS v4, React Router v7, i18next, Socket.IO Client, Recharts, Chart.js, jsPDF, `qrcode.react`, `html5-qrcode`, `groq-sdk`, Firebase
- **Backend:** Node.js, Express 5, MongoDB, Mongoose, Socket.IO, Razorpay, Cloudinary, Twilio, Multer, JWT, bcrypt, Nodemailer, `@google/generative-ai`, Dialogflow

---

## Getting Started

### 1. Clone the Repository
```bash
git clone https://github.com/Kaushalpatil301/Gram-Os.git
cd Gram-Os
```

### 2. Backend Setup
```bash
cd server
npm install
npm run dev       # Starts API + Socket.IO server on http://localhost:8000
```

Additional server scripts in `server/package.json`:
```bash
npm run chatbot   # Starts the standalone AgriBot service (server.js)
npm start         # Production entrypoint (node src/index.js)
```

### 3. Frontend Setup
```bash
cd client
npm install
npm run dev       # Starts Vite dev server on http://localhost:5173
```

---

## Documentation

- [System Architecture](docs/architecture.md)
- [REST & Webhook API Reference](docs/api.md)
- [Client Guide](client/README.md) · [Server Guide](server/README.md)

---

## Author

**Kaushal Patil** · [GitHub](https://github.com/Kaushalpatil301) · [kaushalpatil301@gmail.com](mailto:kaushalpatil301@gmail.com)

## License

Distributed under the [MIT License](LICENSE).
