# GramOS API Reference

Base URL (local development): `http://localhost:8000`

---

## Authentication (`/api/v1/auth`)
- `POST /api/v1/auth/register` — Register a user account
- `POST /api/v1/auth/login` — Authenticate and receive JWT cookies/tokens
- `GET /api/v1/auth/verify-email/:verificationToken` — Verify email address
- `GET /api/v1/auth/refresh-token` — Refresh access token
- `POST /api/v1/auth/forgot-password` & `POST /api/v1/auth/reset-password/:resetToken` — Password recovery
- `PATCH /api/v1/auth/update-role` — Update user role
- `GET /api/v1/auth/farmers` — List registered farmers
- `POST /api/v1/auth/logout`, `GET /api/v1/auth/current-user`, `POST /api/v1/auth/change-password` — Protected session endpoints (`verifyJWT`)

---

## Products & Pricing (`/api/v1/products`)
- `GET /api/v1/products` & `GET /api/v1/products/:id` — Query marketplace listings
- `GET /api/v1/products/farmer/:email` & `GET /api/v1/products/farmer/:email/stats` — Farmer catalog & statistics
- `POST /api/v1/products` & `PATCH /api/v1/products/:id` — Create/update produce listings with image upload (`multer` + Cloudinary)
- `DELETE /api/v1/products/:id` — Remove listing
- `POST /api/v1/products/:id/predict-price` & `POST /api/v1/products/predict-price-add` — Price prediction
- `POST /api/v1/products/:id/analyze-profit` — Profit margin analysis

---

## Inventory & Market Intelligence (`/api/v1/inventory`, `/api/v1/market`)
- `GET /api/v1/inventory/retailer/:retailerEmail/forecast` — Demand forecast
- `GET /api/v1/inventory/retailer/:retailerEmail/levels` — Current inventory levels
- `GET /api/v1/inventory/retailer/:retailerEmail/waste-analysis` — Spoilage & waste metrics
- `GET /api/v1/inventory/retailer/:retailerEmail/insights` & `.../alerts` — Actionable inventory alerts
- `GET /api/v1/market/intelligence` — Regional market intelligence by `locality`, `soil`, and `produce`

---

## Marketplace Payments (`/api/v1/marketplace`)
- `POST /api/v1/marketplace/create-order` — Create a Razorpay order
- `POST /api/v1/marketplace/verify-payment` — Verify Razorpay HMAC-SHA256 payment signature

---

## Jobs, Loans, Profiles & Rural Services
- **Jobs (`/api/v1/jobs`):** `GET/POST /`, `GET /my-posted`, `GET /workers`, `GET /:id`, `POST /:id/apply`, `PATCH /:id/close`, `PATCH /:jobId/applications/:appId`
- **Loans (`/api/v1/loans`):** `GET /banks`, `POST /request`, `GET /user-requests`
- **Profiles (`/api/v1/profile`):** `GET/PUT /me`, `GET /users/:role`, `GET /:role/:userId`
- **Rural Learning & Schemes (`/api/v1/villager`):** `GET /schemes`, `GET /courses`, `GET /modules`
- **Voice Webhooks:** `POST /voice`, `POST /voice/process`
