# Technical Specification Document (SPEC)
## Training & Meeting Room Booking Tool (Prototype v1.0)

* **Document Version:** 1.0
* **Target Product:** Government Entity Internal Room Booking Tool (Prototype)
* **Primary UI Language:** Arabic (`lang="ar"`)
* **Layout Direction:** Right-to-Left (`dir="rtl"`)
* **Deployment Target:** Local Browser Execution (Zero-cost, Offline-capable Prototype)

---

## 1. Executive Summary & Architecture Overview

### 1.1 System Purpose
This specification defines the technical architecture for **v1.0 Prototype** of the Training and Meeting Room Booking Tool. The application allows government employees to view predefined training and meeting rooms, check real-time slot availability, and submit booking requests, while allowing a Room Administrator to review, approve, reject (with mandatory reasons), edit, or cancel bookings.

### 1.2 Architectural Pattern (Zero-Backend Local Prototype)
To achieve zero operational cost, instant local demo execution on a personal computer, and zero external service dependencies:
* **Architecture Type:** Client-Side Single-Page Application (SPA) / Self-Contained Web App.
* **External Integrations:** None. No external authentication (SSO), SMS/Email gateways, calendar APIs, or cloud databases are required for v1.0.
* **Persistence Layer:** Browser `localStorage` for persisting mock data across page reloads on the demo machine, paired with a **"Reset Demo Data"** utility button to restore the initial seed state during presentations.

### 1.3 Recommended Technology Stack
* **Core Markup & Styling:** HTML5 (`dir="rtl"`), CSS3 / Tailwind CSS (or lightweight CSS variables for responsive Desktop & Mobile layouts).
* **Application Logic:** Vanilla JavaScript (ES6+) or React (compiled/bundled into a standalone local build or single-file HTML/JS distribution so it runs directly on the user's machine without complex server setup).
* **Typography:** System Arabic-friendly sans-serif fonts (e.g., *IBM Plex Sans Arabic*, *Cairo*, or *Tajawal* with local system fallbacks).

---

## 2. Role Simulation & Access Control (Prototype Scope)

### 2.1 Top-Bar Role Switcher
Because real identity verification is out of scope for v1.0, authentication is replaced by a persistent **Role Switcher** pinned in the top navigation bar:
* **Role A: Employee (`employee`)**
  * Simulated Active User Profile (pre-populated in mock state, e.g., `أحمد العتيبي` — `إدارة التطوير والتدريب`).
  * Can view all 3 predefined rooms and their availability slots.
  * Can submit new booking requests.
  * Can view, edit, or cancel **only** bookings belonging to their simulated employee profile (`employeeId === currentUser.id`).
  * Cannot view details of other employees' bookings (other employees' slots appear simply as **"غير متاح / محجوز"** on the availability timeline without exposing requester names, departments, or purposes).
  * Cannot approve or confirm any booking.
* **Role B: Room Administrator (`admin`)**
  * Full visibility into all booking requests across all employees and departments.
  * Can filter/view requests by status (`قيد المراجعة`, `تمت الموافقة`, `مرفوض`).
  * Can approve pending requests or reject them (enforcing a non-empty rejection reason).
  * Can edit or cancel any booking regardless of creator.

---

## 3. Data Models & Storage Schema

All application state is serialized as JSON inside `localStorage` under a versioned key (e.g., `gov_room_booking_v1`).

### 3.1 Room Model (`rooms`) — Static / Read-Only
Predefined in application constants; cannot be added, edited, or deleted via the UI in v1.0:

| `id` | `name` (Arabic) | `capacity` |
| :--- | :--- | :--- |
| `room-1` | قاعة التدريب الأولى | `20` |
| `room-2` | قاعة التدريب الثانية | `30` |
| `room-3` | قاعة الاجتماعات الكبرى | `15` |

```json
{
  "id": "room-1",
  "name": "قاعة التدريب الأولى",
  "capacity": 20
}
```

### 3.2 Booking Request Model (`bookings`)
Each booking record stored in `localStorage` adheres to the following schema:

```json
{
  "id": "bk-1001",
  "roomId": "room-1",
  "date": "2026-12-20",
  "startTime": "09:00",
  "endTime": "11:00",
  "attendeesCount": 14,
  "purpose": "ورشة عمل التحول الرقمي",
  "employeeId": "emp-01",
  "employeeName": "أحمد العتيبي",
  "department": "إدارة التطوير والتدريب",
  "status": "pending",
  "rejectionReason": null,
  "createdAt": "2026-12-16T08:30:00Z",
  "updatedAt": "2026-12-16T08:30:00Z"
}
```

### 3.3 Enumerations & Status Mapping
* `status` allowed values:
  * `"pending"` $\rightarrow$ UI Label: **«قيد المراجعة»** (Blocks slot temporarily)
  * `"approved"` $\rightarrow$ UI Label: **«تمت الموافقة»** (Blocks slot permanently unless edited/cancelled)
  * `"rejected"` $\rightarrow$ UI Label: **«مرفوض»** (Releases slot; requires `rejectionReason` string)
  * `"cancelled"` $\rightarrow$ UI Label: **«ملغى»** (Optional soft-delete state or hard removal from active bookings; releases slot immediately)

---

## 4. Business Rules & Validation Engine

Every create or update action **must** pass the following deterministic validation rules before writing to `localStorage`:

### 4.1 Working Days Validation
* Allowed days: **Sunday (`0`) through Thursday (`4`)** in JavaScript `Date.prototype.getDay()`.
* Friday (`5`) and Saturday (`6`) are strictly blocked.
* **Error Handling:** Selecting a weekend date disables submission and displays an inline Arabic validation error: *"عذرًا، الحجز متاح خلال أيام العمل الرسمية فقط (من الأحد إلى الخميس)."*

### 4.2 Working Hours & Duration Rules
* **Operating Window:** `07:30` (450 minutes from midnight) to `15:30` (930 minutes from midnight).
* **Time Granularity:** Time selectors operate in **30-minute increments** (`07:30`, `08:00`, `08:30`, ..., `15:30`).
* **Minimum & Maximum Duration:**
  * Minimum booking duration: **30 minutes** ($endTime - startTime \ge 30\text{ min}$).
  * Maximum booking duration: **4 hours / 240 minutes** ($endTime - startTime \le 240\text{ min}$).
  * End time must be strictly greater than start time ($endTime > startTime$).
* **Boundary Check:** $startTime \ge \text{07:30}$ AND $endTime \le \text{15:30}$.

### 4.3 Capacity Validation
* `attendeesCount` must be a positive integer ($attendeesCount \ge 1$).
* `attendeesCount` must not exceed the selected room's `capacity` ($attendeesCount \le room.capacity$).
* **Error Handling:** If $attendeesCount > room.capacity$, submission is blocked and an alert banner states: *"عدد الحضور المدخل يتجاوز السعة الاستيعابية للقاعة المختارة ([S] شخصًا)."*

### 4.4 Conflict Detection & Temporary Slot Locking Algorithm
A time conflict exists for the same `roomId` and `date` if an existing booking has `status` in `["pending", "approved"]` (excluding the current booking's own `id` when editing) and satisfies standard interval overlap:

$$\text{NewStart} < \text{ExistingEnd} \quad \land \quad \text{NewEnd} > \text{ExistingStart}$$

* **Temporary Hold Behavior:** Because both `"pending"` and `"approved"` statuses are included in the conflict check, submitting a request immediately holds the slot against competing requests.
* **Slot Release Behavior:** If the Room Administrator changes a booking's status to `"rejected"`, or if either role cancels the booking, it is excluded from active conflict checks, making the time slot immediately available again.

### 4.5 Booking Modification Re-Approval Rule
* When an **Employee** edits any detail of their own booking (whether its current status is `"pending"`, `"approved"`, or `"rejected"`), the system validates the updated fields against Sections 4.1–4.4, clears any prior `rejectionReason`, and **automatically resets `status` to `"pending"` (`قيد المراجعة`)**.
* When a **Room Administrator** edits a booking, they can save updates while preserving or explicitly setting the approval status.

---

## 5. Seed Demo Data Specification

Upon initial launch (when `localStorage` is empty) or when the user clicks **"إعادة ضبط البيانات التجريبية" (Reset Demo Data)**, the application initializes with **4 pre-configured bookings** covering all workflow states and roles:

1. **Approved Booking (Current Simulated Employee):**
   * **Room:** قاعة التدريب الأولى (`room-1`)
   * **Date:** Next upcoming working day
   * **Time:** `08:30` – `10:30`
   * **Attendees:** `15` | **Purpose:** `برنامج تأهيل الموظفين الجدد`
   * **Requester:** `أحمد العتيبي` (`emp-01` - Current Employee)
   * **Status:** `approved` (`تمت الموافقة`)
2. **Pending Booking (Current Simulated Employee):**
   * **Room:** قاعة الاجتماعات الكبرى (`room-3`)
   * **Date:** Next upcoming working day
   * **Time:** `11:00` – `12:30`
   * **Attendees:** `10` | **Purpose:** `اجتماع مراجعة مؤشرات الأداء`
   * **Requester:** `أحمد العتيبي` (`emp-01` - Current Employee)
   * **Status:** `pending` (`قيد المراجعة`)
3. **Rejected Booking with Reason (Current Simulated Employee):**
   * **Room:** قاعة التدريب الثانية (`room-2`)
   * **Date:** Two working days ahead
   * **Time:** `09:00` – `12:00`
   * **Attendees:** `25` | **Purpose:** `ملتقى الإدارات الداخلي`
   * **Requester:** `أحمد العتيبي` (`emp-01` - Current Employee)
   * **Status:** `rejected` (`مرفوض`)
   * **Rejection Reason:** `القاعة محجوزة لصيانة أجهزة العرض الصوتية والمرئية في هذا التوقيت.`
4. **Pending/Approved Booking by Another Employee (Privacy & Conflict Test):**
   * **Room:** قاعة التدريب الأولى (`room-1`)
   * **Date:** Next upcoming working day
   * **Time:** `13:00` – `15:00`
   * **Attendees:** `18` | **Purpose:** `ورشة الأمن السيبراني`
   * **Requester:** `سارة المنصور` (`emp-02` - `إدارة تقنية المعلومات`)
   * **Status:** `pending` (`قيد المراجعة`)
   * *Note:* Visible in full to the **Room Administrator**, while visible to **Employee (`emp-01`)** strictly as an unavailable/blocked time slot without personal details.

---

## 6. User Interface & Functional Flows (RTL / Responsive)

### 6.1 Global Layout & Responsiveness
* **Directionality:** Root element `<html lang="ar" dir="rtl">`. All icons, timelines, tables, and form labels align right-to-left.
* **Responsive Breakpoints:**
  * **Desktop ($\ge 1024\text{px}$):** Side-by-side layout displaying room cards/availability schedule alongside the booking form or request management table.
  * **Mobile ($< 768\text{px}$):** Stacked single-column cards, touch-friendly time pickers, and responsive modal dialogs.

### 6.2 Employee View Components
1. **Rooms & Availability Explorer:**
   * Displays the 3 room cards with Name, Capacity badge, and interactive Date/Time availability slots (30-min blocks from `07:30` to `15:30` color-coded as *Available* vs. *Unavailable*).
2. **Quick Booking Form (< 1 Minute Flow):**
   * Pre-fills selected room/date if clicked from the availability view.
   * Inputs: Room dropdown, Date picker (disabling Fri/Sat visually), Start Time (`07:30`–`15:00`), End Time (`08:00`–`15:30`), Attendees count (numeric), Purpose (text).
   * Real-time inline validation feedback prior to submission.
3. **My Bookings List (`طلباتي`):**
   * Filtered strictly to `employeeId === currentUser.id`.
   * Displays status badges (`قيد المراجعة`, `تمت الموافقة`, `مرفوض`), highlights the rejection reason box when `status === "rejected"`, and provides **Edit (`تعديل`)** and **Cancel (`إلغاء`)** actions.

### 6.3 Room Administrator View Components
1. **All Requests & Schedule Dashboard:**
   * Filter tabs: `الكل` (All), `قيد المراجعة` (Pending - with counter badge), `تمت الموافقة` (Approved), `مرفوض` (Rejected).
   * Displays full metadata: Room, Date, Time range, Attendees/Capacity ratio, Requester Name, Department, Purpose, and Status.
2. **Approval / Rejection Workflow:**
   * **Approve (`موافقة`):** One-click action updating `status` to `"approved"`.
   * **Reject (`رفض`):** Opens a modal requiring a mandatory text input for `rejectionReason`. The confirm-rejection button remains disabled until non-whitespace text is entered.
3. **Admin Edit & Cancel Controls:**
   * Ability to modify booking time/room (subject to conflict & capacity checks) or cancel any booking with a confirmation prompt.

---

## 7. Acceptance Criteria Verification Matrix

| PRD ID | Requirement Summary | Technical Implementation & Verification |
| :--- | :--- | :--- |
| **AC-01** | View 3 predefined rooms & capacities | Rendered from static `ROOMS` constant (`20`, `30`, `15`). |
| **AC-02** | Submit booking with all required fields | Form validates Room, Date, Start/End Time, Attendees, and Purpose. |
| **AC-03** | New request defaults to `قيد المراجعة` | `status` initialized to `"pending"` on creation. |
| **AC-04** | Not confirmed until Admin approves | Only Admin role exposes the `"Approve"` action handler. |
| **AC-05** | Admin views all & approves/rejects | Admin view queries unfiltered `bookings` array in `localStorage`. |
| **AC-06** | Mandatory rejection reason shown to Employee | Rejection modal enforces `rejectionReason.trim().length > 0`; rendered on Employee's booking card. |
| **AC-07** | Display all 3 statuses to Employee | Status badge component maps `"pending"`, `"approved"`, `"rejected"`. |
| **AC-08** | Prevent overlapping bookings & hold pending slots | Overlap algorithm checks both `"pending"` and `"approved"` states. |
| **AC-09** | Release slot upon rejection | `"rejected"` status is excluded from the active overlap filter. |
| **AC-10** | Employee cannot view/edit others' bookings | Employee view filters list by `emp-01` and masks details on timeline. |
| **AC-11** | Employee manages own; Admin manages all | Role-based action guards on Edit/Cancel handlers; Employee edit resets status to `"pending"`. |
| **AC-12** | Block submission exceeding room capacity | Validation checks `attendeesCount <= room.capacity` and shows alert. |
| **AC-13** | Block bookings outside Sun–Thu, 07:30–15:30 | Date day-of-week check (`0..4`) + time window check (`07:30..15:30`) + 30m–4h duration bounds. |
| **AC-14** | Arabic RTL on Desktop & Mobile | `<html lang="ar" dir="rtl">` + responsive CSS grid/flexbox. |
| **AC-15** | Complete booking submission in < 1 minute | Streamlined single-screen form with 30-min dropdowns and instant validation. |

---

## 8. Out of Scope & Future Production Roadmap

* **Out of Scope (v1.0):** Real SSO authentication, backend database/API server, room CRUD management, email/SMS notifications, calendar sync, usage analytics, and hospitality/IT support ticketing.
* **Future Migration Path (v2.0+):** Replace the `localStorage` repository adapter with REST/GraphQL API endpoints backed by a relational database (e.g., PostgreSQL) and integrate enterprise SSO (OAuth2 / OpenID Connect) in place of the top-bar Role Switcher.