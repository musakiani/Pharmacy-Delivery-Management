# Manual Testing Checklist — PharmaDeliver MVP

Use this checklist for local development and demo testing after running `npm run seed` in the backend.

---

## Prerequisites

| Step | Command / Action | Expected result | Common failure | Fix |
|------|------------------|-----------------|----------------|-----|
| 1 | MongoDB running locally or Atlas URI in `backend/.env` | Mongo accepts connections | `ECONNREFUSED` | Start MongoDB service |
| 2 | `cd backend && npm install` | Dependencies installed | npm errors | Delete `node_modules`, reinstall |
| 3 | `copy .env.example .env` (Windows) or `cp .env.example .env` | `.env` file exists | Missing env vars | Copy example file |
| 4 | Set `MONGODB_URI` and `JWT_SECRET` in `.env` | Server can connect | Seed/server crash on start | Fill required vars |
| 5 | `npm run seed` | Demo data created, credentials printed | Duplicate key / validation error | Check MongoDB logs; re-run seed |
| 6 | `npm run dev` | `Server running on port 5000` | Port in use | Change `PORT` or stop other process |
| 7 | `GET http://localhost:5000/api/health` | `{ "status": "ok" }` | Connection refused | Backend not running |
| 8 | Mobile: set `EXPO_PUBLIC_API_URL` to LAN IP (not localhost on device) | App reaches API | Network error on phone | Use `ipconfig` LAN IP |

---

## 1. Health check

**Steps:** Open `http://localhost:5000/api/health` in browser or curl.

**Expected:** JSON with `"status": "ok"`.

**Common failure:** Connection refused → backend not started.

---

## 2. Admin login

**Steps:**
1. Open mobile app → Login
2. Email: `admin@demopharmacy.com`
3. Password: `Admin123!`

**Expected:** Redirect to Admin Dashboard with stats and recent orders.

**Common failure:** Network error → wrong API URL in `mobile/.env`.

---

## 3. Admin dashboard

**Steps:** View Dashboard tab after login.

**Expected:**
- Today's overview shows total, pending, in-progress, delivered, failed counts
- Recent orders list is populated
- Quick actions visible

**Common failure:** All zeros → seed not run or orders created outside today's date range. Re-run `npm run seed`.

---

## 4. Orders list

**Steps:** Open **Orders** tab.

**Expected:** 15 demo orders with mixed statuses (pending, assigned, in progress, delivered, failed).

**Common failure:** Empty list → not logged in as admin or wrong pharmacy.

---

## 5. Create new order

**Steps:**
1. Orders → FAB (+) or Create Order
2. Fill patient name, phone, addresses, notes
3. Submit

**Expected:** Order appears in list with status `pending`.

**Common failure:** 400 validation → required fields missing.

---

## 6. Assign driver

**Steps:**
1. Open a **pending** order
2. Assign driver → choose Ali Khan, Sara Ahmed, or John Smith
3. Confirm

**Expected:** Status becomes `assigned`; driver appears on order detail.

**Common failure:** No drivers in list → run seed again.

---

## 7. Admin logout

**Steps:** Settings → Sign Out → confirm.

**Expected:** Returned to login screen.

---

## 8. Driver login

**Steps:**
1. Login as `ali.driver@demopharmacy.com` / `Driver123!`

**Expected:** Driver Home with assigned deliveries summary.

**Tip:** Sara and John accounts also have active/failed/completed orders for varied testing.

---

## 9. View assigned deliveries

**Steps:** Open **Deliveries** tab.

**Expected:** Active orders assigned to logged-in driver (Ali sees most active + completed history).

**Common failure:** Empty → logged in as driver with no assignments; try Ali or check seed.

---

## 10. Open delivery detail

**Steps:** Tap an assigned delivery.

**Expected:** Patient name, address, phone, status actions, map link.

---

## 11. Mark as picked up

**Steps:** On an `assigned` order → update status to **Picked Up**.

**Expected:** Status changes; appears in driver home as in progress.

**Common failure:** 400 invalid transition → order not in `assigned` state.

---

## 12. Mark as on the way

**Steps:** On a `picked_up` order → **On the Way**.

**Expected:** Status updates; map tab may show active delivery.

---

## 13. Submit proof of delivery

**Steps:**
1. On `on_the_way` order → **Delivered**
2. Complete proof screen (photo + GPS)

**Expected:** Proof saved; order moves to `delivered`.

**Common failure:** Upload error → check backend `uploads/` folder exists and permissions.

---

## 14. Mark as delivered

**Steps:** Complete delivery flow after proof.

**Expected:** Order status `delivered`; removed from active driver list.

---

## 15. Failed delivery flow

**Steps:**
1. Login as `sara.driver@demopharmacy.com` or use a new assigned order
2. Mark as failed → select reason (e.g. Patient not home)

**Expected:** Status `failed`; reason stored; visible in admin order detail.

---

## 16. Driver logout

**Steps:** Profile → Sign Out.

**Expected:** Login screen.

---

## 17. Admin — confirm delivered order

**Steps:**
1. Login as admin again
2. Open a delivered order

**Expected:** Status `delivered`; proof of delivery visible (demo photo URL `/uploads/demo-proof.jpg`).

---

## 18. Reports

**Steps:** Open **Reports** tab → try Today / This Week / This Month.

**Expected:**
- Summary: totals, delivered, failed, pending, in-progress, success rate
- Driver performance: Ali (high), Sara (includes failed), John (active)

**Common failure:** Empty for "Today" → some seeded orders may fall outside range if testing after midnight; switch to **This Week**.

---

## 19. Patients module

**Steps:** Patients tab → list, search, open patient, add patient.

**Expected:** 10 seeded UK patients; create adds new record.

---

## 20. Staff login (optional)

**Steps:** `staff@demopharmacy.com` / `Staff123!`

**Expected:** Admin access with staff role (orders, patients; limited settings).

---

## Reset demo data

```bash
cd backend
npm run seed
```

This clears and recreates demo orders, patients, proofs, and driver profiles for **Demo Care Pharmacy** only. User passwords are reset to documented demo values.

---

## Demo accounts quick reference

| Role | Email | Password |
|------|-------|----------|
| Pharmacy Admin | admin@demopharmacy.com | Admin123! |
| Staff | staff@demopharmacy.com | Staff123! |
| Driver (Ali — bike, high performer) | ali.driver@demopharmacy.com | Driver123! |
| Driver (Sara — car, has failed) | sara.driver@demopharmacy.com | Driver123! |
| Driver (John — van, active) | john.driver@demopharmacy.com | Driver123! |
