# Pharmacy Delivery Management App — Design

## 1. System Architecture

```
┌─────────────────────────────┐
│      React Native App       │
│   (Expo SDK 54 / Router)    │
│                             │
│  Admin Flow  │  Driver Flow │
└──────┬───────┴──────┬───────┘
       │              │
       ▼              ▼
┌─────────────────────────────┐
│     Axios API Client        │
│  (central service layer)    │
└──────────────┬──────────────┘
               │ REST / JSON
               ▼
┌─────────────────────────────┐
│   Node.js + Express API     │
│        (TypeScript)         │
│                             │
│  Auth │ Orders │ Drivers    │
│  Proof │ Reports │ Users    │
└──────────────┬──────────────┘
               │ Mongoose
               ▼
┌─────────────────────────────┐
│          MongoDB            │
└─────────────────────────────┘
```

---

## 2. Project Structure

### Mobile (`mobile/`)

```
mobile/
├── app/
│   ├── _layout.tsx                  # Root layout with auth guard
│   ├── index.tsx                    # Splash / redirect screen
│   ├── (auth)/
│   │   ├── _layout.tsx
│   │   ├── login.tsx
│   │   └── forgot-password.tsx
│   ├── (admin)/
│   │   ├── _layout.tsx              # Admin tab navigator
│   │   ├── dashboard.tsx
│   │   ├── orders/
│   │   │   ├── index.tsx            # Orders list
│   │   │   ├── create.tsx
│   │   │   ├── [orderId].tsx        # Order details
│   │   │   ├── edit.tsx
│   │   │   └── assign-driver.tsx
│   │   ├── drivers/
│   │   │   ├── index.tsx            # Drivers list
│   │   │   └── [driverId].tsx       # Driver details
│   │   ├── reports.tsx
│   │   └── settings.tsx
│   └── (driver)/
│       ├── _layout.tsx              # Driver tab navigator
│       ├── home.tsx
│       ├── deliveries.tsx
│       ├── delivery/
│       │   └── [orderId].tsx
│       ├── proof/
│       │   └── [orderId].tsx
│       ├── failed-reason/
│       │   └── [orderId].tsx
│       ├── route-map.tsx
│       ├── history.tsx
│       └── profile.tsx
├── src/
│   ├── components/
│   │   ├── ui/
│   │   │   ├── PrimaryButton.tsx
│   │   │   ├── FormInput.tsx
│   │   │   ├── Card.tsx
│   │   │   ├── StatusBadge.tsx
│   │   │   ├── LoadingScreen.tsx
│   │   │   ├── EmptyState.tsx
│   │   │   └── ErrorState.tsx
│   │   ├── orders/
│   │   │   ├── OrderCard.tsx
│   │   │   └── OrderStatusTimeline.tsx
│   │   └── drivers/
│   │       └── DriverCard.tsx
│   ├── constants/
│   │   ├── colors.ts
│   │   ├── statusConfig.ts
│   │   └── apiEndpoints.ts
│   ├── services/
│   │   ├── api.ts                   # Axios instance + interceptors
│   │   ├── authService.ts
│   │   ├── orderService.ts
│   │   ├── driverService.ts
│   │   ├── patientService.ts
│   │   └── reportService.ts
│   ├── store/
│   │   ├── authStore.ts             # Zustand auth store
│   │   ├── orderStore.ts
│   │   └── driverStore.ts
│   ├── types/
│   │   ├── auth.types.ts
│   │   ├── order.types.ts
│   │   ├── driver.types.ts
│   │   ├── patient.types.ts
│   │   └── api.types.ts
│   └── utils/
│       ├── formatters.ts
│       ├── validators.ts
│       └── storage.ts
├── .env.example
├── app.json
├── package.json
└── tsconfig.json
```

### Backend (`backend/`)

```
backend/
├── src/
│   ├── config/
│   │   ├── db.ts                    # MongoDB connection
│   │   └── env.ts                   # Validated env vars
│   ├── controllers/
│   │   ├── auth.controller.ts
│   │   ├── user.controller.ts
│   │   ├── pharmacy.controller.ts
│   │   ├── patient.controller.ts
│   │   ├── driver.controller.ts
│   │   ├── order.controller.ts
│   │   ├── proof.controller.ts
│   │   └── report.controller.ts
│   ├── middleware/
│   │   ├── auth.middleware.ts       # JWT verify
│   │   ├── role.middleware.ts       # RBAC
│   │   ├── upload.middleware.ts     # Multer config
│   │   └── errorHandler.ts
│   ├── models/
│   │   ├── User.ts
│   │   ├── Pharmacy.ts
│   │   ├── Patient.ts
│   │   ├── Driver.ts
│   │   ├── DeliveryOrder.ts
│   │   ├── ProofOfDelivery.ts
│   │   └── Notification.ts
│   ├── routes/
│   │   ├── auth.routes.ts
│   │   ├── user.routes.ts
│   │   ├── pharmacy.routes.ts
│   │   ├── patient.routes.ts
│   │   ├── driver.routes.ts
│   │   ├── order.routes.ts
│   │   └── report.routes.ts
│   ├── services/
│   │   ├── auth.service.ts
│   │   ├── order.service.ts
│   │   └── report.service.ts
│   ├── utils/
│   │   ├── jwt.ts
│   │   ├── response.ts              # Consistent response helpers
│   │   └── generateToken.ts
│   ├── app.ts
│   └── server.ts
├── uploads/                         # Local file storage (dev)
├── .env.example
├── package.json
└── tsconfig.json
```

---

## 3. Database Design

### User
```
{
  _id: ObjectId,
  name: String,
  email: String (unique, lowercase),
  phone: String,
  passwordHash: String,
  role: Enum['super_admin','pharmacy_admin','staff','driver'],
  pharmacyId: ObjectId (ref: Pharmacy),
  isActive: Boolean (default: true),
  createdAt: Date,
  updatedAt: Date
}
```

### Pharmacy
```
{
  _id: ObjectId,
  name: String,
  address: { street, city, state, zip, coordinates: {lat, lng} },
  phone: String,
  email: String,
  operatingHours: { open: String, close: String },
  settings: { defaultDeliveryRadius: Number },
  createdAt: Date,
  updatedAt: Date
}
```

### Patient
```
{
  _id: ObjectId,
  pharmacyId: ObjectId (ref: Pharmacy),
  name: String,
  phone: String,
  email: String,
  address: { street, city, state, zip, coordinates: {lat, lng} },
  notes: String,
  createdAt: Date,
  updatedAt: Date
}
```

### Driver
```
{
  _id: ObjectId,
  userId: ObjectId (ref: User),
  pharmacyId: ObjectId (ref: Pharmacy),
  name: String,
  phone: String,
  vehicleType: Enum['bike','car','van','motorcycle'],
  vehicleNumber: String,
  isActive: Boolean,
  currentLocation: { lat: Number, lng: Number, updatedAt: Date },
  createdAt: Date,
  updatedAt: Date
}
```

### DeliveryOrder
```
{
  _id: ObjectId,
  pharmacyId: ObjectId (ref: Pharmacy),
  patientId: ObjectId (ref: Patient),
  driverId: ObjectId (ref: Driver, nullable),
  status: Enum['pending','assigned','picked_up','on_the_way','delivered','failed','cancelled'],
  pickupAddress: { street, city, state, zip, coordinates },
  deliveryAddress: { street, city, state, zip, coordinates },
  deliveryWindowStart: Date,
  deliveryWindowEnd: Date,
  medicationNotes: String,
  driverInstructions: String,
  isRecurring: Boolean,
  codAmount: Number (default: 0),
  paymentStatus: Enum['pending','collected','waived'],
  proofOfDeliveryId: ObjectId (ref: ProofOfDelivery, nullable),
  trackingToken: String (unique),
  statusHistory: [{ status, timestamp, updatedBy }],
  createdAt: Date,
  updatedAt: Date
}
```

### ProofOfDelivery
```
{
  _id: ObjectId,
  orderId: ObjectId (ref: DeliveryOrder),
  type: Enum['photo','signature'],
  imageUrl: String,
  signedBy: String,
  latitude: Number,
  longitude: Number,
  timestamp: Date,
  notes: String,
  createdAt: Date
}
```

### Notification
```
{
  _id: ObjectId,
  orderId: ObjectId (ref: DeliveryOrder),
  patientId: ObjectId (ref: Patient),
  channel: Enum['sms','email','push'],
  type: Enum['order_created','out_for_delivery','delivered','failed'],
  status: Enum['pending','sent','failed'],
  sentAt: Date
}
```

---

## 4. API Design

### Authentication
| Method | Endpoint | Auth | Description |
|--------|----------|------|-------------|
| POST | `/api/auth/login` | No | Login, returns JWT |
| POST | `/api/auth/register` | No | Register new user |
| GET | `/api/auth/me` | Yes | Get current user profile |
| POST | `/api/auth/logout` | Yes | Logout (client clears token) |

### Users
| Method | Endpoint | Auth | Roles |
|--------|----------|------|-------|
| GET | `/api/users` | Yes | super_admin |
| GET | `/api/users/:id` | Yes | admin, self |
| PATCH | `/api/users/:id` | Yes | admin, self |

### Orders
| Method | Endpoint | Auth | Description |
|--------|----------|------|-------------|
| GET | `/api/orders` | Yes | List orders (filtered by pharmacyId) |
| POST | `/api/orders` | Yes | Create order |
| GET | `/api/orders/:id` | Yes | Get order details |
| PATCH | `/api/orders/:id` | Yes | Edit order |
| PATCH | `/api/orders/:id/status` | Yes | Update status |
| PATCH | `/api/orders/:id/assign-driver` | Yes | Assign driver |

### Proof of Delivery
| Method | Endpoint | Auth | Description |
|--------|----------|------|-------------|
| POST | `/api/orders/:id/proof` | Yes | Upload proof |
| GET | `/api/orders/:id/proof` | Yes | Get proof |

### Reports
| Method | Endpoint | Auth | Description |
|--------|----------|------|-------------|
| GET | `/api/reports/summary` | Yes | Summary stats |
| GET | `/api/reports/driver-performance` | Yes | Per-driver stats |

---

## 5. State Management

### Zustand Stores

**authStore**
```typescript
{
  user: User | null,
  token: string | null,
  isLoading: boolean,
  login: (email, password) => Promise<void>,
  logout: () => void,
  loadStoredAuth: () => Promise<void>
}
```

**orderStore**
```typescript
{
  orders: DeliveryOrder[],
  selectedOrder: DeliveryOrder | null,
  isLoading: boolean,
  error: string | null,
  fetchOrders: (filters?) => Promise<void>,
  fetchOrderById: (id) => Promise<void>,
  createOrder: (data) => Promise<void>,
  updateOrderStatus: (id, status) => Promise<void>
}
```

**driverStore**
```typescript
{
  drivers: Driver[],
  selectedDriver: Driver | null,
  assignedDeliveries: DeliveryOrder[],
  isLoading: boolean,
  fetchDrivers: () => Promise<void>,
  fetchAssignedDeliveries: () => Promise<void>,
  updateLocation: (lat, lng) => Promise<void>
}
```

---

## 6. Mobile Navigation Architecture

```
Root _layout.tsx
  ├── (auth)/          ← unauthenticated users
  │   ├── login
  │   └── forgot-password
  ├── (admin)/         ← role: pharmacy_admin | staff
  │   ├── Tab: Dashboard
  │   ├── Tab: Orders (stack)
  │   │   ├── orders/index
  │   │   ├── orders/create
  │   │   ├── orders/[orderId]
  │   │   ├── orders/edit
  │   │   └── orders/assign-driver
  │   ├── Tab: Drivers (stack)
  │   │   ├── drivers/index
  │   │   └── drivers/[driverId]
  │   ├── Tab: Reports
  │   └── Tab: Settings
  └── (driver)/        ← role: driver
      ├── Tab: Home
      ├── Tab: Deliveries (stack)
      │   ├── deliveries
      │   ├── delivery/[orderId]
      │   ├── proof/[orderId]
      │   └── failed-reason/[orderId]
      ├── Tab: Map
      ├── Tab: History
      └── Tab: Profile
```

---

## 7. UI Design System

### Color Tokens
```typescript
export const Colors = {
  primaryNavy:   '#0B1F3A',
  primaryBlue:   '#2563EB',
  successGreen:  '#16A34A',
  warningAmber:  '#F59E0B',
  errorRed:      '#DC2626',
  background:    '#F8FAFC',
  cardBg:        '#FFFFFF',
  textPrimary:   '#111827',
  textSecondary: '#6B7280',
  border:        '#E5E7EB',
}
```

### Status Badge Configuration
```typescript
export const StatusConfig = {
  pending:    { label: 'Pending',     color: '#F59E0B', bg: '#FFFBEB' },
  assigned:   { label: 'Assigned',    color: '#2563EB', bg: '#EFF6FF' },
  picked_up:  { label: 'Picked Up',   color: '#7C3AED', bg: '#F5F3FF' },
  on_the_way: { label: 'On the Way',  color: '#4338CA', bg: '#EEF2FF' },
  delivered:  { label: 'Delivered',   color: '#16A34A', bg: '#F0FDF4' },
  failed:     { label: 'Failed',      color: '#DC2626', bg: '#FEF2F2' },
  cancelled:  { label: 'Cancelled',   color: '#6B7280', bg: '#F9FAFB' },
}
```

### Typography Scale
- Heading 1: 24px, bold, `#111827`
- Heading 2: 20px, semibold, `#111827`
- Heading 3: 16px, semibold, `#111827`
- Body: 14px, regular, `#111827`
- Caption: 12px, regular, `#6B7280`

### Spacing Scale
- xs: 4, sm: 8, md: 16, lg: 24, xl: 32

### Component Specs

**PrimaryButton**
- Height: 52px (driver screens), 44px (admin screens)
- Border radius: 12px
- Background: `#2563EB` (primary), `#0B1F3A` (dark), `#F3F4F6` (secondary)
- Font: 16px, semibold

**Card**
- Background: `#FFFFFF`
- Border radius: 12px
- Shadow: `0 1px 3px rgba(0,0,0,0.08)`
- Padding: 16px

**FormInput**
- Height: 48px
- Border: 1px solid `#E5E7EB`
- Border radius: 8px
- Focus border: `#2563EB`
- Error border: `#DC2626`

**StatusBadge**
- Padding: 4px 10px
- Border radius: 20px (pill)
- Font: 12px, semibold

---

## 8. API Client Architecture

```typescript
// Central Axios instance
const api = axios.create({
  baseURL: process.env.EXPO_PUBLIC_API_URL,
  timeout: 15000,
})

// Request interceptor: attach JWT
api.interceptors.request.use(async (config) => {
  const token = await SecureStore.getItemAsync('auth_token')
  if (token) config.headers.Authorization = `Bearer ${token}`
  return config
})

// Response interceptor: handle 401 → logout
api.interceptors.response.use(
  (res) => res,
  async (error) => {
    if (error.response?.status === 401) {
      // clear token and navigate to login
    }
    return Promise.reject(error)
  }
)
```

---

## 9. Proof of Delivery Flow

```
Driver taps "Mark as Delivered"
    │
    ▼
Proof of Delivery Screen
    ├── Take Photo (Expo Camera / Image Picker)
    ├── Enter "Signed By" name
    ├── Enter notes (optional)
    ├── GPS captured automatically (Expo Location)
    └── Submit
         │
         ▼
POST /api/orders/:id/proof
(multipart/form-data: image + metadata)
         │
         ▼
PATCH /api/orders/:id/status { status: 'delivered' }
         │
         ▼
Navigate back to Driver Home
```

---

## 10. Security Design

- Passwords hashed with `bcrypt` (12 rounds)
- JWT signed with `HS256`, 7-day expiry
- Role middleware applied per route group:
  - `pharmacy_admin | staff` → all admin endpoints
  - `driver` → driver-specific endpoints only
- Multer file size limit: 5MB per upload
- Input validation with `express-validator` or Zod on backend
- CORS configured to allow only the app's origin in production
- Sensitive env vars never committed to version control
