# GramOS Client

React 19 + Vite Progressive Web App (PWA) for **GramOS**.

## Features
- Role-protected dashboards for Farmers, Retailers, Consumers, and Workers (`src/App.jsx`)
- Multilingual interface powered by `i18next` (`public/locales/{bn,en,gu,hi,mr,ta,te}`)
- QR code generation and camera/image scanning (`qrcode.react`, `html5-qrcode`, `qr-scanner`)
- Live WebSocket updates (`socket.io-client`) and crop quality inspection (`src/lib/groq.js`)

## Scripts
```bash
npm install
npm run dev      # Start Vite dev server on http://localhost:5173
npm run build    # Build production bundle
npm run lint     # Run ESLint
npm run preview  # Preview built bundle
```
