# MediSlot Clinic Appointment Booking System (ITUE301 - Set B) (D25CS114)

A full-stack clinic appointment booking platform built with **React (Vite)**, **Express.js**, and **MongoDB (Mongoose)**.

---

## Folder Structure

```
Practical/
├── backend/
│   ├── events/
│   │   └── appointmentEvents.js
│   ├── listeners/
│   │   └── reminderListener.js
│   ├── middleware/
│   │   ├── authGuard.js
│   │   ├── authorize.js
│   │   ├── errorHandler.js
│   │   ├── requestLogger.js
│   │   └── validateAppointment.js
│   ├── models/
│   │   ├── Appointment.js
│   │   ├── Doctor.js
│   │   └── User.js
│   ├── routes/
│   │   ├── appointmentRoutes.js
│   │   ├── authRoutes.js
│   │   └── doctorRoutes.js
│   ├── cache.js
│   ├── seed.js
│   ├── server.js
│   ├── .env.example
│   └── package.json
├── frontend/
│   ├── src/
│   │   ├── components/
│   │   │   ├── AppointmentCard.jsx
│   │   │   ├── NavBar.jsx
│   │   │   └── ProtectedRoute.jsx
│   │   ├── context/
│   │   │   └── AuthContext.jsx
│   │   ├── pages/
│   │   │   ├── BookAppointmentPage.jsx
│   │   │   ├── DoctorPanel.jsx
│   │   │   ├── LoginPage.jsx
│   │   │   └── MyAppointmentsPage.jsx
│   │   ├── App.jsx
│   │   ├── index.css
│   │   └── main.jsx
│   ├── .env.example
│   └── package.json
├── .gitignore
└── README.md
```

---

## Setup & Run Instructions

### 1. MongoDB Setup
1. Start a local MongoDB instance on port `27017` (or create a MongoDB Atlas cluster).
2. In `backend/.env`, set `MONGO_URI`, `JWT_SECRET`, and `PORT` (use `backend/.env.example` as a template).

### 2. Backend Setup
```bash
cd backend
npm install
npm run seed   # Seeds 4 doctors (1 unavailable) + sample patient & doctor accounts
npm start      # Starts Express server with node server.js on http://localhost:5000
```

**Seeded Test Accounts** (password: `password123`):
- **Doctors:**
  - `aarav.mehta@medislot.com` (Dr. Aarav Mehta)
  - `priya.sharma@medislot.com` (Dr. Priya Sharma)
  - `rohan.patel@medislot.com` (Dr. Rohan Patel)
  - `neha.verma@medislot.com` (Dr. Neha Verma)
- **Admin:** `admin@medislot.com`
- **Patient:** `patient@medislot.com`

### 3. Frontend Setup
```bash
cd frontend
npm install
npm run dev    # Starts Vite dev server on http://localhost:5173
```

---

## Task 2: Lazy Loading & Bundle Size Evidence

`DoctorPanel` is lazy-loaded via `React.lazy(() => import('./pages/DoctorPanel'))` and wrapped in `<Suspense fallback={...}>`.

| Build Configuration | Main JS Bundle Size | Separate `DoctorPanel` Chunk |
|---|---|---|
| Without Lazy Loading (eager import) | *Record before-lazy build size* | None |
| With `React.lazy` + `Suspense` | `175.84 kB` (gzip: `57.03 kB`) | `DoctorPanel-C0b7WmIo.js` (`0.36 kB` / gzip: `0.26 kB`) |

---

## Task 3: Richardson Maturity Model

This API reaches **Level 2** of the Richardson Maturity Model.
It uses distinct resource-oriented URIs (`/api/v1/doctors`, `/api/v1/appointments`, `/api/v1/appointments/:id/cancel`), proper HTTP verbs (`GET`, `POST`, `PATCH`) for different operations, and standard HTTP status codes (`200`, `201`, `400`, `401`, `403`, `404`, `409`, `500`), without implementing HATEOAS hypermedia links (Level 3).

---

## Task 5: Caching & Scaling Analysis

### (b) Response-Time Measurements (`GET /api/v1/doctors`)

| Run # | Cache Status (`X-Cache`) | Response Time (ms) |
|---|---|---|
| 1 | MISS | *Measure in Postman* |
| 2 | MISS | *Measure in Postman* |
| 3 | MISS | *Measure in Postman* |
| **Average MISS** | **MISS** | **— ms** |
| 1 | HIT | *Measure in Postman* |
| 2 | HIT | *Measure in Postman* |
| 3 | HIT | *Measure in Postman* |
| **Average HIT** | **HIT** | **— ms** |

**Interpretation:** Cache `HIT` responses are significantly faster because `node-cache` serves the doctor list directly from in-memory RAM instead of querying MongoDB over the network/disk.

### (d) Scaling Analysis (3 Instances Behind a Load Balancer)

Running 3 backend instances behind a load balancer breaks stateful in-memory assumptions:
1. **`node-cache`:** Each instance maintains its own local memory cache, so invalidating `'doctors:all'` on Instance A leaves stale data on Instances B and C; replace it with a shared external cache like **Redis**.
2. **In-process `EventEmitter`:** Events are only heard within the emitting process and are lost if an instance crashes before the 2s timer finishes; replace it with an external message broker/queue such as **BullMQ (Redis)** or **RabbitMQ**.
3. **Slot-clash check:** Two concurrent requests on different instances can both pass `findOne()` before either inserts (race condition); enforce atomicity at the database level using a **MongoDB unique compound partial index** on `{ doctorId: 1, date: 1, timeSlot: 1 }` where `status: { $ne: 'cancelled' }`.
These changes keep every API instance **stateless**, allowing horizontal scaling without shared-memory conflicts.
