# Pharmacy Delivery Management App — Requirements

## Overview

A mobile-first pharmacy delivery management platform that enables pharmacies to create and manage medication delivery orders, assign them to drivers, track deliveries in real time, notify patients, and collect proof of delivery.

Two primary roles drive the MVP:
1. **Pharmacy Admin / Staff** — manages orders, drivers, and reporting
2. **Driver** — executes deliveries, updates statuses, captures proof

---

## Functional Requirements

### 1. Authentication

| ID | Requirement |
|----|-------------|
| AUTH-01 | Users can log in with email and password |
| AUTH-02 | JWT access token is stored securely using Expo Secure Store |
| AUTH-03 | Role-based navigation redirects users to the correct app section on login |
| AUTH-04 | Users can log out, clearing all stored tokens |
| AUTH-05 | Forgot password screen exists as a placeholder (no email sending in MVP) |
| AUTH-06 | All protected routes require a valid JWT; expired tokens redirect to login |

---

### 2. Admin / Pharmacy Staff Module

#### 2.1 Dashboard

| ID | Requirement |
|----|-------------|
| ADMIN-01 | Dashboard displays total orders today, pending, in-progress, delivered, and failed counts |
| ADMIN-02 | Dashboard shows a list of recent orders with status badges |
| ADMIN-03 | Dashboard has quick-action buttons: Create Order, View All Orders, View Drivers |

#### 2.2 Delivery Orders

| ID | Requirement |
|----|-------------|
| ADMIN-04 | Admin can view a paginated, filterable list of all delivery orders |
| ADMIN-05 | Admin can filter orders by status, date range, and driver |
| ADMIN-06 | Admin can create a new delivery order with patient info, addresses, medication notes, delivery window, COD amount |
| ADMIN-07 | Admin can view full order details including patient info, driver info, status history, and proof of delivery |
| ADMIN-08 | Admin can edit an existing order (before it is picked up) |
| ADMIN-09 | Admin can assign or reassign a driver to an order |
| ADMIN-10 | Admin can manually change an order status |
| ADMIN-11 | Admin can cancel an order |

#### 2.3 Drivers

| ID | Requirement |
|----|-------------|
| ADMIN-12 | Admin can view a list of all drivers with active/inactive status |
| ADMIN-13 | Admin can view driver details including vehicle info and current delivery |
| ADMIN-14 | Admin can create a new driver account |
| ADMIN-15 | Admin can activate or deactivate a driver |

#### 2.4 Reports

| ID | Requirement |
|----|-------------|
| ADMIN-16 | Reports screen shows summary stats: total deliveries, success rate, failed rate, average delivery time |
| ADMIN-17 | Reports screen shows per-driver performance: deliveries completed, failed, on-time rate |

#### 2.5 Proof of Delivery

| ID | Requirement |
|----|-------------|
| ADMIN-18 | Admin can view proof of delivery (photo and metadata) for completed orders |

---

### 3. Driver Module

| ID | Requirement |
|----|-------------|
| DRV-01 | Driver home screen shows today's assigned deliveries with a summary count |
| DRV-02 | Driver can view a list of all assigned deliveries sorted by delivery window |
| DRV-03 | Driver can view full delivery details: patient name, address, medication notes, COD amount |
| DRV-04 | Driver can open the delivery address in the device's native maps / navigation app |
| DRV-05 | Driver can mark a delivery as **picked up** |
| DRV-06 | Driver can mark a delivery as **on the way** |
| DRV-07 | Driver can mark a delivery as **delivered** — triggers proof-of-delivery capture |
| DRV-08 | Driver can mark a delivery as **failed** — must select a reason |
| DRV-09 | Failed delivery reasons: "Patient not home", "Wrong address", "Patient refused", "Other" |
| DRV-10 | Proof of delivery capture: photo via device camera or image picker |
| DRV-11 | Proof of delivery metadata: GPS coordinates (via Expo Location), timestamp, signed-by name, notes |
| DRV-12 | Driver can record cash-on-delivery amount if the order requires it |
| DRV-13 | Driver can view delivery history (past completed/failed deliveries) |
| DRV-14 | Driver can view and edit their own profile (name, phone, vehicle info) |

---

### 4. Delivery Order Statuses

| Status | Description |
|--------|-------------|
| `pending` | Order created, no driver assigned |
| `assigned` | Driver assigned, not yet picked up |
| `picked_up` | Driver picked up the medication from pharmacy |
| `on_the_way` | Driver is en route to patient |
| `delivered` | Delivery completed successfully |
| `failed` | Delivery attempt failed |
| `cancelled` | Order cancelled by admin |

Valid transitions:
- `pending` → `assigned` (admin assigns driver)
- `assigned` → `picked_up` (driver action)
- `picked_up` → `on_the_way` (driver action)
- `on_the_way` → `delivered` | `failed` (driver action)
- Any status → `cancelled` (admin only)

---

### 5. Data Models

#### Patient Information (per order)
- Full name (required)
- Phone number (required)
- Email (optional)
- Delivery address (required): street, city, state, zip, coordinates
- Delivery notes
- Medication / package notes

#### Driver Information
- Name, email, phone
- Vehicle type (bike, car, van, motorcycle)
- Vehicle number
- Active / inactive status
- Current location (lat/lng, updated by driver app)

#### Proof of Delivery
- Order ID
- Type: `photo` | `signature` (signature is placeholder in MVP)
- Image URL / local file path
- Signed by (name string)
- Latitude, longitude
- Timestamp
- Notes

---

### 6. Non-Functional Requirements

| ID | Requirement |
|----|-------------|
| NFR-01 | All API endpoints require authentication except login and register |
| NFR-02 | Passwords are hashed using bcrypt (min 10 rounds) |
| NFR-03 | JWT tokens expire after 7 days; refresh token strategy is out of scope for MVP |
| NFR-04 | API returns consistent JSON error responses with `success`, `message`, and optional `errors` fields |
| NFR-05 | Mobile app handles network errors gracefully with user-visible error states |
| NFR-06 | All forms validate input client-side using Zod before submitting |
| NFR-07 | Environment variables used for all secrets and configurable values |
| NFR-08 | File uploads are structured for easy migration to cloud storage (S3/Cloudinary) |
| NFR-09 | Role-based access control enforced on both frontend (routing) and backend (middleware) |
| NFR-10 | App supports both iOS and Android via Expo managed workflow |

---

### 7. Out of Scope (MVP)

- Real-time push notifications (structure planned, not implemented)
- Public patient tracking page
- Route optimization algorithm
- Recurring delivery scheduling
- Multi-pharmacy admin portal
- Email / SMS sending
- Payment gateway integration
- Refresh token rotation
