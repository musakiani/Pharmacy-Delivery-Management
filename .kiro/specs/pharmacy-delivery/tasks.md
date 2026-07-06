# Pharmacy Delivery Management App — Tasks

## Phase 1: Project Setup + Auth + Shared Components

### Task 1.1 — Initialize Backend Project
- [ ] Create `backend/` directory with `package.json`
- [ ] Install dependencies: `express`, `typescript`, `mongoose`, `jsonwebtoken`, `bcrypt`, `multer`, `cors`, `dotenv`, `express-validator`
- [ ] Configure `tsconfig.json`
- [ ] Create `src/config/env.ts` for validated env vars
- [ ] Create `src/config/db.ts` for MongoDB connection
- [ ] Create `src/app.ts` (Express app setup, CORS, JSON body parser)
- [ ] Create `src/server.ts` (start server, connect DB)
- [ ] Create `.env.example`

### Task 1.2 — Backend: Shared Utilities
- [ ] Create `src/utils/response.ts` — `sendSuccess()` and `sendError()` helpers
- [ ] Create `src/utils/jwt.ts` — `signToken()` and `verifyToken()` helpers
- [ ] Create `src/utils/generateToken.ts` — random tracking token generator
- [ ] Create `src/middleware/errorHandler.ts` — global error handler
- [ ] Create `src/middleware/auth.middleware.ts` — JWT verification middleware
- [ ] Create `src/middleware/role.middleware.ts` — role-based access control

### Task 1.3 — Backend: User & Auth Models
- [ ] Create `src/models/User.ts` Mongoose model
- [ ] Create `src/models/Pharmacy.ts` Mongoose model

### Task 1.4 — Backend: Auth API
- [ ] Create `src/controllers/auth.controller.ts`
  - [ ] `POST /api/auth/register`
  - [ ] `POST /api/auth/login`
  - [ ] `GET /api/auth/me`
  - [ ] `POST /api/auth/logout`
- [ ] Create `src/routes/auth.routes.ts`
- [ ] Register routes in `app.ts`

### Task 1.5 — Initialize Mobile Project
- [ ] Create `mobile/` directory
- [ ] Init Expo project: `npx create-expo-app mobile --template blank-typescript`
- [ ] Install dependencies:
  - `expo-router`, `axios`, `zustand`
  - `react-hook-form`, `@hookform/resolvers`, `zod`
  - `react-native-maps`, `expo-location`
  - `expo-image-picker`, `expo-camera`
  - `expo-secure-store`
- [ ] Configure `app.json` (name, slug, scheme for deep linking)
- [ ] Configure `tsconfig.json`
- [ ] Create `.env.example` with `EXPO_PUBLIC_API_URL`
- [ ] Create `app/_layout.tsx` root layout with auth guard

### Task 1.6 — Mobile: Design System Constants
- [ ] Create `src/constants/colors.ts`
- [ ] Create `src/constants/statusConfig.ts`
- [ ] Create `src/constants/apiEndpoints.ts`

### Task 1.7 — Mobile: Shared UI Components
- [ ] Create `src/components/ui/PrimaryButton.tsx`
- [ ] Create `src/components/ui/FormInput.tsx`
- [ ] Create `src/components/ui/Card.tsx`
- [ ] Create `src/components/ui/StatusBadge.tsx`
- [ ] Create `src/components/ui/LoadingScreen.tsx`
- [ ] Create `src/components/ui/EmptyState.tsx`
- [ ] Create `src/components/ui/ErrorState.tsx`

### Task 1.8 — Mobile: Type Definitions
- [ ] Create `src/types/auth.types.ts`
- [ ] Create `src/types/order.types.ts`
- [ ] Create `src/types/driver.types.ts`
- [ ] Create `src/types/patient.types.ts`
- [ ] Create `src/types/api.types.ts`

### Task 1.9 — Mobile: API Service Layer
- [ ] Create `src/services/api.ts` — Axios instance with interceptors
- [ ] Create `src/services/authService.ts`
- [ ] Create `src/store/authStore.ts` — Zustand auth store
- [ ] Create `src/utils/storage.ts` — SecureStore wrappers

### Task 1.10 — Mobile: Auth Screens
- [ ] Create `app/index.tsx` — Splash / redirect screen
- [ ] Create `app/(auth)/_layout.tsx`
- [ ] Create `app/(auth)/login.tsx` — Login form with email/password, Zod validation
- [ ] Create `app/(auth)/forgot-password.tsx` — Placeholder screen

---

## Phase 2: Admin Module + Order APIs

### Task 2.1 — Backend: Remaining Models
- [ ] Create `src/models/Patient.ts`
- [ ] Create `src/models/Driver.ts`
- [ ] Create `src/models/DeliveryOrder.ts` (with `statusHistory` array)
- [ ] Create `src/models/ProofOfDelivery.ts`
- [ ] Create `src/models/Notification.ts`

### Task 2.2 — Backend: Patient API
- [ ] Create `src/controllers/patient.controller.ts`
  - [ ] `GET /api/patients`
  - [ ] `POST /api/patients`
  - [ ] `GET /api/patients/:id`
  - [ ] `PATCH /api/patients/:id`
- [ ] Create `src/routes/patient.routes.ts`

### Task 2.3 — Backend: Driver API
- [ ] Create `src/controllers/driver.controller.ts`
  - [ ] `GET /api/drivers`
  - [ ] `POST /api/drivers`
  - [ ] `GET /api/drivers/:id`
  - [ ] `PATCH /api/drivers/:id`
  - [ ] `GET /api/drivers/me/deliveries`
- [ ] Create `src/routes/driver.routes.ts`

### Task 2.4 — Backend: Delivery Order API
- [ ] Create `src/controllers/order.controller.ts`
  - [ ] `GET /api/orders` (with filters: status, driverId, date range)
  - [ ] `POST /api/orders` (auto-generate `trackingToken`)
  - [ ] `GET /api/orders/:id`
  - [ ] `PATCH /api/orders/:id`
  - [ ] `PATCH /api/orders/:id/status` (validate state transitions)
  - [ ] `PATCH /api/orders/:id/assign-driver`
- [ ] Create `src/routes/order.routes.ts`

### Task 2.5 — Mobile: Order Store & Service
- [ ] Create `src/services/orderService.ts`
- [ ] Create `src/services/patientService.ts`
- [ ] Create `src/services/driverService.ts`
- [ ] Create `src/store/orderStore.ts`
- [ ] Create `src/store/driverStore.ts`

### Task 2.6 — Mobile: Admin Layout & Navigation
- [ ] Create `app/(admin)/_layout.tsx` — Tab navigator (Dashboard, Orders, Drivers, Reports, Settings)

### Task 2.7 — Mobile: Admin Dashboard Screen
- [ ] Create `app/(admin)/dashboard.tsx`
  - [ ] Summary stat cards (total, pending, in-progress, delivered, failed)
  - [ ] Recent orders list
  - [ ] Quick action buttons

### Task 2.8 — Mobile: Orders List Screen
- [ ] Create `app/(admin)/orders/index.tsx`
  - [ ] List of orders with `OrderCard` component
  - [ ] Filter bar (status chips)
  - [ ] Pull-to-refresh
  - [ ] Empty state
  - [ ] FAB to create order

### Task 2.9 — Mobile: Create Order Screen
- [ ] Create `app/(admin)/orders/create.tsx`
  - [ ] Patient info form (name, phone, email, address)
  - [ ] Delivery window picker
  - [ ] Medication notes field
  - [ ] Driver instructions field
  - [ ] COD amount field
  - [ ] Zod validation
  - [ ] Submit → `POST /api/orders`

### Task 2.10 — Mobile: Order Details Screen
- [ ] Create `app/(admin)/orders/[orderId].tsx`
  - [ ] Patient info section
  - [ ] Status badge + status history timeline
  - [ ] Driver info section
  - [ ] Proof of delivery section (if completed)
  - [ ] Action buttons: Edit, Assign Driver, Change Status, Cancel

### Task 2.11 — Mobile: Edit Order Screen
- [ ] Create `app/(admin)/orders/edit.tsx`
  - [ ] Pre-populated form (same fields as Create)
  - [ ] Only editable when status is `pending` or `assigned`

### Task 2.12 — Mobile: Assign Driver Screen
- [ ] Create `app/(admin)/orders/assign-driver.tsx`
  - [ ] List of active drivers with radio selection
  - [ ] Submit → `PATCH /api/orders/:id/assign-driver`

### Task 2.13 — Mobile: Drivers List Screen
- [ ] Create `app/(admin)/drivers/index.tsx`
  - [ ] List of drivers with `DriverCard` component
  - [ ] Active/inactive filter
  - [ ] Add driver button

### Task 2.14 — Mobile: Driver Details Screen (Admin View)
- [ ] Create `app/(admin)/drivers/[driverId].tsx`
  - [ ] Driver profile info
  - [ ] Current delivery (if any)
  - [ ] Recent deliveries list
  - [ ] Activate/deactivate toggle

---

## Phase 3: Driver Module + Status Updates

### Task 3.1 — Mobile: Driver Layout & Navigation
- [ ] Create `app/(driver)/_layout.tsx` — Tab navigator (Home, Deliveries, Map, History, Profile)

### Task 3.2 — Mobile: Driver Home Screen
- [ ] Create `app/(driver)/home.tsx`
  - [ ] Greeting with driver name
  - [ ] Today's summary (total assigned, completed, pending)
  - [ ] Next delivery card
  - [ ] Quick start button

### Task 3.3 — Mobile: Assigned Deliveries Screen
- [ ] Create `app/(driver)/deliveries.tsx`
  - [ ] List of assigned/in-progress deliveries
  - [ ] Sorted by delivery window
  - [ ] Pull-to-refresh
  - [ ] Empty state when no deliveries

### Task 3.4 — Mobile: Delivery Details Screen (Driver)
- [ ] Create `app/(driver)/delivery/[orderId].tsx`
  - [ ] Patient name, address, phone (tap to call)
  - [ ] Medication notes
  - [ ] COD amount (if applicable)
  - [ ] Open in Maps button
  - [ ] Status action buttons:
    - "Mark as Picked Up" (when `assigned`)
    - "Mark as On the Way" (when `picked_up`)
    - "Mark as Delivered" → navigate to proof screen
    - "Report Failed" → navigate to failed reason screen

### Task 3.5 — Backend: Status Update Validation
- [ ] Enforce valid status transitions in `order.controller.ts`
- [ ] Append to `statusHistory` on every status change
- [ ] Driver can only update orders assigned to them

### Task 3.6 — Mobile: Route Map Screen
- [ ] Create `app/(driver)/route-map.tsx`
  - [ ] React Native Maps with delivery pin
  - [ ] Current driver location via Expo Location
  - [ ] "Navigate" button opens native maps app

---

## Phase 4: Proof of Delivery + Failed Flow + Reports

### Task 4.1 — Backend: Proof of Delivery API
- [ ] Create `src/middleware/upload.middleware.ts` — Multer config (disk storage, 5MB limit)
- [ ] Create `src/controllers/proof.controller.ts`
  - [ ] `POST /api/orders/:id/proof` — accept multipart/form-data
  - [ ] `GET /api/orders/:id/proof`
- [ ] Save file to `uploads/` directory (cloud-storage-ready structure)
- [ ] Link `ProofOfDelivery` document to `DeliveryOrder`

### Task 4.2 — Mobile: Proof of Delivery Screen
- [ ] Create `app/(driver)/proof/[orderId].tsx`
  - [ ] Camera / Image Picker button
  - [ ] Image preview
  - [ ] "Signed By" text input
  - [ ] Notes input
  - [ ] GPS auto-captured (Expo Location)
  - [ ] COD amount confirmation (if applicable)
  - [ ] Submit → `POST /api/orders/:id/proof` → then mark as delivered

### Task 4.3 — Mobile: Failed Delivery Reason Screen
- [ ] Create `app/(driver)/failed-reason/[orderId].tsx`
  - [ ] Radio options: "Patient not home", "Wrong address", "Patient refused", "Other"
  - [ ] "Other" shows text input
  - [ ] Submit → `PATCH /api/orders/:id/status { status: 'failed', reason }`

### Task 4.4 — Backend: Reports API
- [ ] Create `src/controllers/report.controller.ts`
  - [ ] `GET /api/reports/summary` — total, delivered, failed, pending, in-progress counts
  - [ ] `GET /api/reports/driver-performance` — per driver: completed, failed, on-time rate
- [ ] Create `src/routes/report.routes.ts`

### Task 4.5 — Mobile: Reports Screen
- [ ] Create `app/(admin)/reports.tsx`
  - [ ] Summary stat cards
  - [ ] Driver performance table/list
  - [ ] Date range picker (today, this week, this month)

### Task 4.6 — Mobile: Delivery History Screen (Driver)
- [ ] Create `app/(driver)/history.tsx`
  - [ ] List of past deliveries (delivered + failed)
  - [ ] Filter: this week / this month
  - [ ] Tap to view details

---

## Phase 5: Polish, Maps & Settings

### Task 5.1 — Mobile: Driver Profile Screen
- [ ] Create `app/(driver)/profile.tsx`
  - [ ] Display driver info
  - [ ] Edit name, phone, vehicle info
  - [ ] Logout button

### Task 5.2 — Mobile: Admin Settings Screen
- [ ] Create `app/(admin)/settings.tsx`
  - [ ] Display current user profile
  - [ ] Edit name, phone
  - [ ] Logout button

### Task 5.3 — Mobile: Order Status Timeline Component
- [ ] Create `src/components/orders/OrderStatusTimeline.tsx`
  - [ ] Visual step indicator for all statuses
  - [ ] Highlights current status

### Task 5.4 — Mobile: OrderCard Component
- [ ] Create `src/components/orders/OrderCard.tsx`
  - [ ] Patient name, address summary
  - [ ] Status badge
  - [ ] Delivery window
  - [ ] Driver name (if assigned)

### Task 5.5 — Mobile: DriverCard Component
- [ ] Create `src/components/drivers/DriverCard.tsx`
  - [ ] Driver name, phone
  - [ ] Vehicle type icon
  - [ ] Active/inactive indicator
  - [ ] Current delivery count

### Task 5.6 — Backend: Pharmacy API
- [ ] Create `src/controllers/pharmacy.controller.ts`
  - [ ] `GET /api/pharmacies`
  - [ ] `POST /api/pharmacies`
  - [ ] `GET /api/pharmacies/:id`
  - [ ] `PATCH /api/pharmacies/:id`
- [ ] Create `src/routes/pharmacy.routes.ts`

### Task 5.7 — Backend: User API
- [ ] Create `src/controllers/user.controller.ts`
  - [ ] `GET /api/users`
  - [ ] `GET /api/users/:id`
  - [ ] `PATCH /api/users/:id`
- [ ] Create `src/routes/user.routes.ts`

### Task 5.8 — Documentation & README
- [ ] Create `README.md` at root with:
  - [ ] Project overview
  - [ ] Prerequisites
  - [ ] Backend setup instructions
  - [ ] Mobile setup instructions
  - [ ] Environment variable reference
  - [ ] API overview
  - [ ] Seeding instructions (create first admin user)

### Task 5.9 — Final QA
- [ ] Test all auth flows (login, logout, role redirect)
- [ ] Test full order lifecycle: create → assign → picked_up → on_the_way → delivered
- [ ] Test proof of delivery submission
- [ ] Test failed delivery flow
- [ ] Test admin reports
- [ ] Verify error states render correctly
- [ ] Verify empty states render correctly
- [ ] Verify loading states show on all async operations

---

## Task Dependency Map

```
1.1 → 1.2 → 1.3 → 1.4    (backend core)
1.5 → 1.6 → 1.7 → 1.8 → 1.9 → 1.10    (mobile core)

1.4 + 1.9 → 2.1 → 2.2 → 2.3 → 2.4    (backend models + APIs)
2.4 + 2.5 → 2.6 → 2.7 → 2.8 → 2.9 → 2.10 → 2.11 → 2.12    (admin screens)
2.3 → 2.13 → 2.14    (driver management)

2.4 → 3.1 → 3.2 → 3.3 → 3.4 → 3.5 → 3.6    (driver screens)

3.5 → 4.1 → 4.2 → 4.3    (proof + failed flow)
4.4 → 4.5    (reports)
3.4 → 4.6    (history)

All above → 5.1 → 5.2 → 5.3 → 5.4 → 5.5 → 5.6 → 5.7 → 5.8 → 5.9
```
