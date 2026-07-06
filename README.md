# PharmaDeliver — Pharmacy Delivery Management App

A production-style MVP for managing pharmacy medication deliveries.
Built with **React Native (Expo SDK 54)** on the frontend and **Node.js / Express / MongoDB** on the backend.

---

## ⚠️ Important Warnings

| # | Warning |
|---|---------|
| 1 | **Never use `localhost` as the API URL on a physical device.** Use your machine's LAN IP (e.g. `http://192.168.1.10:5000/api`). |
| 2 | **Change `JWT_SECRET`** in `backend/.env` before any deployment. The default value is not secure. |
| 3 | **Move file uploads to S3 or Cloudinary** before going to production. Local disk is not suitable for production. |
| 4 | **Configure `ALLOWED_ORIGINS`** in `backend/.env` to match your app's actual domain/IP before deploying. |
| 5 | **Push notifications** are structurally planned (Notification model exists) but not implemented in this MVP. |

---

## Features

### Admin / Pharmacy Staff
- Dashboard with live delivery stats (today / week / month)
- Create, view, edit, and cancel delivery orders
- Inline patient creation when creating an order
- Assign drivers to orders
- Full order status lifecycle tracking
- View proof-of-delivery photos + GPS metadata
- Driver management (create, activate/deactivate)
- Per-driver performance reports

### Driver
- Assigned deliveries list sorted by delivery window
- Full delivery detail view with tap-to-call patient
- Status updates: Assigned → Picked Up → On the Way → Delivered / Failed
- One-tap "Open in Maps" navigation
- Photo proof-of-delivery capture (camera or gallery)
- GPS coordinates auto-captured at submission
- Cash-on-delivery amount collection
- Failed delivery with selectable reasons
- Delivery history (completed + failed)

---

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Mobile | React Native, Expo SDK 54, Expo Router v4 |
| State | Zustand |
| Forms | React Hook Form + Zod |
| HTTP | Axios (with JWT interceptors) |
| Maps | React Native Maps |
| Location | Expo Location |
| Camera / Gallery | Expo Image Picker + Expo Camera |
| Auth Storage | Expo SecureStore |
| Backend | Node.js 18+, Express, TypeScript |
| Database | MongoDB + Mongoose |
| Auth | JWT (HS256, 7-day expiry) + bcrypt (12 rounds) |
| File Uploads | Multer (disk storage, cloud-ready) |

---

## Folder Structure

```
/
├── backend/
│   ├── src/
│   │   ├── config/         env.ts, db.ts
│   │   ├── controllers/    auth, user, pharmacy, patient, driver, order, proof, report
│   │   ├── middleware/     auth (JWT), role (RBAC), upload (Multer), errorHandler
│   │   ├── models/         User, Pharmacy, Patient, Driver, DeliveryOrder, ProofOfDelivery, Notification
│   │   ├── routes/         7 route files
│   │   └── utils/          jwt, response helpers, tracking token, seed script
│   ├── uploads/            Proof-of-delivery images (dev only)
│   ├── postman-collection.json
│   ├── .env.example
│   └── package.json
│
└── mobile/
    ├── app/
    │   ├── (auth)/         login, forgot-password
    │   ├── (admin)/        dashboard, orders (list/create/edit/details/assign), drivers, reports, settings
    │   └── (driver)/       home, deliveries, delivery-detail, proof, failed-reason, map, history, profile
    └── src/
        ├── components/     PrimaryButton, FormInput, Card, StatusBadge, LoadingScreen, EmptyState, ErrorState,
        │                   OrderCard, OrderStatusTimeline, DriverCard
        ├── constants/      colors, statusConfig, apiEndpoints
        ├── services/       api (Axios), auth, order, driver, patient, pharmacy, report
        ├── store/          authStore, orderStore, driverStore
        ├── types/          auth, order, driver, api
        └── utils/          formatters, storage (SecureStore), validators
```

---

## Prerequisites

- **Node.js 18+** — https://nodejs.org
- **MongoDB** — local install or [MongoDB Atlas](https://www.mongodb.com/atlas) free tier
- **Expo Go** app on your phone, or an iOS/Android simulator
- Optional: Android Studio (for Android emulator) or Xcode (for iOS simulator)

---

## Backend Setup

```bash
cd backend

# 1. Copy and configure environment variables
copy .env.example .env
# Edit .env — at minimum set MONGODB_URI and change JWT_SECRET

# 2. Install dependencies
npm install

# 3. Ensure MongoDB is running
#    macOS (Homebrew):   brew services start mongodb-community
#    Windows (service):  net start MongoDB
#    Or use MongoDB Atlas and set MONGODB_URI to your Atlas connection string

# 4. Seed the database (creates full demo dataset — see "Demo Data / Local Testing" below)
npm run seed

# 5. Start the development server
npm run dev
# → API running at http://localhost:5000
# → Health check: GET http://localhost:5000/api/health
```

---

## Demo Data / Local Testing

The seed script populates realistic **UK demo data** for end-to-end app testing. It is **idempotent**: re-running it clears and recreates demo orders, patients, proofs, and driver profiles for the demo pharmacy only — it does not wipe your entire database.

### Quick start (Windows)

```bash
cd backend
npm install
copy .env.example .env
# Edit .env — set MONGODB_URI and JWT_SECRET
npm run seed
npm run dev
```

### Quick start (macOS / Linux)

```bash
cd backend
npm install
cp .env.example .env
npm run seed
npm run dev
```

### What gets created

| Resource | Count | Notes |
|----------|-------|-------|
| Pharmacy | 1 | Demo Care Pharmacy, 221B Baker Street, London |
| Users | 5 | 1 admin, 1 staff, 3 drivers |
| Patients | 10 | UK names, London addresses |
| Delivery orders | 15 | Mixed statuses for dashboard & reports |
| Proof of delivery | 3 | Linked to delivered orders |
| Driver profiles | 3 | Bike, car, van |

**Order status breakdown:** 3 pending · 3 assigned · 2 picked_up · 2 on_the_way · 3 delivered · 2 failed

**Driver story for reports:**
- **Ali Khan** — most completed deliveries (high performer)
- **Sara Ahmed** — includes a failed delivery
- **John Smith** — active in-progress deliveries

### Demo login credentials

| Role | Email | Password |
|------|-------|----------|
| Pharmacy Admin | admin@demopharmacy.com | Admin123! |
| Staff | staff@demopharmacy.com | Staff123! |
| Driver (Ali — bike) | ali.driver@demopharmacy.com | Driver123! |
| Driver (Sara — car) | sara.driver@demopharmacy.com | Driver123! |
| Driver (John — van) | john.driver@demopharmacy.com | Driver123! |

### Reset demo data

```bash
cd backend
npm run seed
```

Passwords are reset to the values above. Only data belonging to **Demo Care Pharmacy** is cleared and recreated.

### Recommended testing flow

1. `npm run seed` → `npm run dev`
2. Login as **admin** → check dashboard, orders, patients, reports
3. Create order → assign driver
4. Logout → login as **ali.driver@demopharmacy.com**
5. Walk delivery: assigned → picked up → on the way → proof → delivered
6. Logout → login as admin → confirm delivered + proof
7. Test failed delivery with **sara.driver@demopharmacy.com**

Full step-by-step checklist: [docs/manual-testing-checklist.md](docs/manual-testing-checklist.md)

---

## Mobile Setup

```bash
cd mobile

# 1. Copy and configure environment variables
copy .env.example .env

# 2. Edit mobile/.env:
#    EXPO_PUBLIC_API_URL=http://<YOUR_LAN_IP>:5000/api
#
#    ⚠️ Use your machine's LAN IP, NOT localhost, when testing on a physical device.
#    Find your LAN IP:
#      Windows: ipconfig  (look for IPv4 Address)
#      macOS:   ifconfig  (look for inet under en0)

# 3. Install dependencies
npm install --legacy-peer-deps

# 4. Start Expo
npx expo start
```

Then:
- Press `i` → iOS simulator
- Press `a` → Android emulator
- Scan the QR code with **Expo Go** on a physical device

---

## Demo Accounts

See **[Demo Data / Local Testing](#demo-data--local-testing)** above for full credentials and seed instructions.

| Role | Email | Password |
|------|-------|----------|
| Pharmacy Admin | admin@demopharmacy.com | Admin123! |
| Staff | staff@demopharmacy.com | Staff123! |
| Driver (Ali) | ali.driver@demopharmacy.com | Driver123! |
| Driver (Sara) | sara.driver@demopharmacy.com | Driver123! |
| Driver (John) | john.driver@demopharmacy.com | Driver123! |

---

## Environment Variables

### Backend (`backend/.env`)

| Variable | Required | Description | Example |
|----------|----------|-------------|---------|
| `PORT` | No | Server port | `5000` |
| `NODE_ENV` | No | Environment | `development` |
| `MONGODB_URI` | **Yes** | MongoDB connection string | `mongodb://localhost:27017/pharmacy_delivery` |
| `JWT_SECRET` | **Yes** | Secret for signing JWTs — **change before production** | any 32+ char random string |
| `JWT_EXPIRES_IN` | No | Token expiry | `7d` |
| `UPLOAD_DIR` | No | Local upload folder | `uploads` |
| `MAX_FILE_SIZE` | No | Max proof photo size in bytes | `5242880` (5 MB) |
| `ALLOWED_ORIGINS` | No | CORS allowed origins (comma-separated) | `http://localhost:3000,exp://192.168.1.10:8081` |

### Mobile (`mobile/.env`)

| Variable | Required | Description | Example |
|----------|----------|-------------|---------|
| `EXPO_PUBLIC_API_URL` | **Yes** | Backend API base URL | `http://192.168.1.10:5000/api` |
| `EXPO_PUBLIC_GOOGLE_MAPS_KEY` | No | Google Maps API key (Android) | your key from Google Cloud Console |

---

## API Overview

### Authentication
```
POST   /api/auth/register    { name, email, phone, password, role }
POST   /api/auth/login       { email, password }  → returns { user, token, driverProfile }
GET    /api/auth/me          (requires Bearer token)
POST   /api/auth/logout      (requires Bearer token)
```

### Orders
```
GET    /api/orders                  ?status=&driverId=&page=1&limit=20
POST   /api/orders                  { patient: {...} | patientId, pickupAddress, deliveryAddress, ... }
GET    /api/orders/:id
PATCH  /api/orders/:id              (edit — pending/assigned only)
PATCH  /api/orders/:id/status       { status, notes?, failedReason? }
PATCH  /api/orders/:id/assign-driver { driverId }
POST   /api/orders/:id/proof        multipart/form-data (image, type, signedBy, latitude, longitude, notes)
GET    /api/orders/:id/proof
```

### Drivers
```
GET    /api/drivers                  ?isActive=true
POST   /api/drivers                  { name, email, phone, vehicleType, vehicleNumber, password }
GET    /api/drivers/:id
PATCH  /api/drivers/:id
GET    /api/drivers/me/deliveries    (driver role only — returns active deliveries)
```

### Patients
```
GET    /api/patients                 ?search=
POST   /api/patients                 { name, phone, email?, address, notes? }
GET    /api/patients/:id
PATCH  /api/patients/:id
```

### Reports
```
GET    /api/reports/summary              ?range=today|week|month
GET    /api/reports/driver-performance   ?range=today|week|month
```

### Health
```
GET    /api/health   → { status: "ok", timestamp, version }
```

---

## Order Status Flow

```
pending ──(assign driver)──→ assigned
assigned ──(driver picks up)──→ picked_up
picked_up ──(driver departs)──→ on_the_way
on_the_way ──(delivered + proof)──→ delivered
on_the_way ──(failed + reason)──→ failed
any status ──(admin cancels)──→ cancelled
```

---

## Role Permissions

| Role | Orders | Drivers | Patients | Reports | Users |
|------|--------|---------|----------|---------|-------|
| `super_admin` | Full | Full | Full | Full | Full |
| `pharmacy_admin` | Full | Full | Full | Full | Own pharmacy |
| `staff` | Full | View | Full | View | Self |
| `driver` | Own only | Own profile | — | — | Self |

---

## Testing the API

### Import Postman Collection
1. Open Postman
2. Click **Import**
3. Select `backend/postman-collection.json`
4. Set the `base_url` variable to your server URL
5. Run "Login (Admin)" first — it auto-saves the token to `{{token}}`

### Sample cURL Commands

**Login:**
```bash
curl -X POST http://localhost:5000/api/auth/login \
  -H "Content-Type: application/json" \
  -d '{"email":"admin@demopharmacy.com","password":"Admin123!"}'
```

**Create an order:**
```bash
curl -X POST http://localhost:5000/api/orders \
  -H "Authorization: Bearer YOUR_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{
    "patient": {
      "name": "Jane Smith",
      "phone": "+1555123456",
      "address": {"street":"456 Oak Ave","city":"New York","state":"NY","zip":"10002"}
    },
    "pickupAddress": {"street":"123 Main St","city":"New York","state":"NY","zip":"10001"},
    "deliveryAddress": {"street":"456 Oak Ave","city":"New York","state":"NY","zip":"10002"},
    "medicationNotes": "Keep refrigerated",
    "codAmount": 25.50
  }'
```

**Assign a driver:**
```bash
curl -X PATCH http://localhost:5000/api/orders/ORDER_ID/assign-driver \
  -H "Authorization: Bearer YOUR_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"driverId":"DRIVER_ID"}'
```

**Update order status (driver):**
```bash
curl -X PATCH http://localhost:5000/api/orders/ORDER_ID/status \
  -H "Authorization: Bearer DRIVER_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"status":"picked_up"}'
```

**Health check:**
```bash
curl http://localhost:5000/api/health
```

---

## Developer Testing Checklist

### iOS Simulator
- [ ] `npx expo start` → press `i`
- [ ] Login with admin account → verify redirects to Admin Dashboard
- [ ] Login with driver account → verify redirects to Driver Home
- [ ] Create an order, assign driver, walk through full status flow
- [ ] Proof of delivery screen — use photo picker (camera works in simulator since iOS 14)
- [ ] Logout → verify redirect to login

### Android Emulator
- [ ] `npx expo start` → press `a`
- [ ] Same flow as iOS
- [ ] Check Maps tab — requires `EXPO_PUBLIC_GOOGLE_MAPS_KEY` set for Google Maps on Android
- [ ] Test back button behavior on Android

### Expo Go (Physical Device)
- [ ] Ensure `EXPO_PUBLIC_API_URL` uses your machine's LAN IP, not `localhost`
- [ ] Scan QR code with Expo Go
- [ ] Test camera capture on Proof of Delivery screen
- [ ] Test GPS location capture — check permissions dialog appears
- [ ] Test "Open in Maps" button → should open native maps app
- [ ] Test pull-to-refresh on Orders List and Driver Home

---

## Common Errors and Fixes

| Error | Cause | Fix |
|-------|-------|-----|
| `Network request failed` on physical device | `localhost` in API URL | Set `EXPO_PUBLIC_API_URL` to your LAN IP in `mobile/.env` |
| `MongoServerError: connect ECONNREFUSED` | MongoDB not running | Start MongoDB service |
| `JsonWebTokenError: invalid signature` | Wrong `JWT_SECRET` | Ensure backend and any existing tokens use the same secret |
| `403 Forbidden` on driver endpoints | Wrong role token | Use the driver account token for driver endpoints |
| `400 Invalid order ID` | Malformed MongoDB ObjectId in URL | Ensure the ID is a valid 24-character hex string |
| `409 Email already in use` | Duplicate user email | Use a different email or delete the existing user |
| Maps blank on Android | Missing Google Maps API key | Add `EXPO_PUBLIC_GOOGLE_MAPS_KEY` in `mobile/.env` |
| `expo-secure-store` error in Expo Go | SecureStore not supported in web | Test on iOS/Android only, not Expo web |

---

## Production Checklist

- [ ] Generate a strong `JWT_SECRET` (32+ random characters)
- [ ] Set `NODE_ENV=production` in backend
- [ ] Use a MongoDB Atlas cluster (not local MongoDB)
- [ ] Move file uploads to S3 or Cloudinary (swap Multer `storage` in `upload.middleware.ts`)
- [ ] Set `ALLOWED_ORIGINS` to your actual production domain
- [ ] Add HTTPS (use a reverse proxy like nginx or deploy to a platform like Railway/Render)
- [ ] Add rate limiting to auth endpoints (install `express-rate-limit`)
- [ ] Set up push notifications (Expo Notifications + backend notification service)
- [ ] Change demo account passwords or delete them
- [ ] Add production environment variables to your deployment platform
- [ ] Run `npm run build` in `backend/` and deploy the `dist/` folder
- [ ] Submit mobile app to App Store / Play Store (run `npx expo build`)
