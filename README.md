# MyTickets — Event Ticket Booking System

A concert/event ticket-selling system built for the Introduction to Databases course (CS311V, Fall 2026) at Tan Tao University.

---

## Overview

MyTickets automates the full lifecycle of a ticket: defining venues, zones and seats; creating events with per-zone pricing; issuing one ticket per seat; reserving and paying; automatically releasing unpaid tickets; checking tickets at the gate via QR code; and reporting sales.

Live music is growing fast in Vietnam, and a single show can have thousands of people trying to buy tickets at the same moment. Sales have to be fast, accurate and safe under heavy concurrency. MyTickets keeps all data in a MySQL relational database and enforces the most important business rules **inside the database itself** (constraints, triggers and stored procedures), so the data stays correct no matter which client connects:

- a seat is sold only once;
- at most 2 tickets per customer per event;
- 15-minute payment window;
- each ticket can be checked in only once.

---

## Features

- **Authentication** — customers and admins log in through the same username/password system. Customers register themselves; the admin account is configured in the backend (`.env`), not stored in the database. Passwords are hashed.
- **Venue, zone & seat management** — create/update venues, split them into zones, and define the seat map per zone. No two seats in the same zone can share a row and number.
- **Event management** — create an event at exactly one venue with `sale_start`, `start_time` and `end_time`. Event status is not stored; it is derived from time: `UPCOMING`, `ON_SALE` or `STARTED`.
- **Zone pricing** — admin sets a price per zone for each event; a zone without a price is not on sale. The same zone can have different prices in different events.
- **Ticket issuing** — when a zone is priced for an event, one ticket per seat is generated automatically, each with a unique QR code and a status of `AVAILABLE`, `RESERVED` or `SOLD`. Remaining seats are counted from `AVAILABLE` tickets, not stored separately.
- **Browse & select** — customers pick a **zone and quantity** (1–2), not specific seats. The system assigns the first available seats in row/number order so groups sit together, using row locks so two customers never get the same seat.
- **Booking & reservation** — placing an order reserves the selected tickets (`RESERVED`). One order contains tickets of exactly one event and one zone; each customer is limited to 2 tickets per event across all `PENDING`/`PAID` orders.
- **Payment** — order status is `PENDING`, `PAID` or `FAILED`. Supported methods: `MOMO`, `VNPAY`, `BANKING`, `CARD` (payment is simulated, no real gateway). A `PENDING` order becomes `FAILED` if the customer cancels or the deadline passes (15 minutes after booking, or event start, whichever comes first), and its tickets go back to `AVAILABLE`. `PAID` orders cannot be cancelled or refunded.
- **Customer management** — name, email and phone linked to the login account; each email belongs to exactly one account.
- **Gate check-in** — scan the QR code; only `SOLD` tickets are valid and each ticket can be checked in once (`checkin_at` is recorded).
- **Data integrity** — NOT NULL, UNIQUE, CHECK, ENUM and foreign-key constraints plus triggers and stored procedures reject invalid data even if it gets past the UI or backend.

---

## Architecture

```
[Web client (HTML / CSS / JavaScript)]
        |  HTTP requests (REST API, JSON, session cookie)
        v
[Python backend (Flask)]  ── background job (APScheduler, every minute)
        |  PyMySQL (CALL stored procedures)
        v
[MySQL 8 (localhost)]
```

- **Client** — two web interfaces served by Flask: the customer UI (browse events, choose zone and quantity, order, pay) and the admin dashboard (venues, zones, seats, events, pricing, check-in).
- **Backend** — validates input and permissions, then calls stored procedures (register, place order, pay, cancel, check in). An APScheduler job calls `sp_expire_orders` every minute to fail overdue orders.
- **Database** — MySQL 8 running locally. Each team member builds their own database from the same scripts in `database/`.

---

## Tech Stack

| Layer | Technology |
|---|---|
| Frontend | HTML, CSS, JavaScript (served by Flask), qrcode.js |
| Backend | Python, Flask |
| Database | MySQL 8 (PyMySQL driver) |

### Libraries

| Library | Used for |
|---|---|
| Flask | Web server, REST API, serving frontend pages |
| PyMySQL | Connecting to and calling MySQL |
| cryptography | PyMySQL SSL support |
| python-dotenv | Reading configuration from `.env` |
| APScheduler | Background job that expires overdue orders every minute |
| Werkzeug | Password hashing and verification (ships with Flask) |
| itsdangerous | Signing and verifying QR payment tokens (ships with Flask) |
| qrcode.js | Drawing QR codes in the browser |

---

## Project Structure

```
.
├── backend/     # Flask API (backend.py, account.py, admin_api.py, pay_qr.py, ...), .env, requirements.txt
├── frontend/    # Customer & admin web pages (HTML, CSS, JavaScript)
├── database/    # SQL scripts: tables, seed, triggers, views, procedures, tests
├── SETUP_GUIDE.md
└── README.md
```

---

## Database

The schema has **9 tables**: `venue`, `zone`, `seat`, `event`, `has_price`, `ticket`, `orders`, `users`, `customer`.

```
venue 1─N zone 1─N seat
venue 1─N event
event M─N zone        (via has_price, attribute: price)
event 1─N ticket N─1 seat
orders 1─N ticket
customer 1─N orders
users 1─1 customer
```

The design is in BCNF. Foreign keys use `CASCADE` for data that only makes sense with its parent (e.g. deleting a venue removes its zones and seats) and `RESTRICT` for transactional data (events/seats with tickets, customers with orders).

### Scripts (run in this order)

| File | Content |
|---|---|
| `01_create_table.sql` | Creates the 9 tables with PK, UNIQUE, CHECK, ENUM and FK |
| `02_seed.sql` | Sample data |
| `03_trigger.sql` | 6 triggers enforcing business rules |
| `04_view.sql` | 4 views for display and statistics |
| `05_procedure.sql` | 2 functions and 8 stored procedures |
| `99_tests.sql` | Tests for constraints and triggers |

### Views, functions, procedures

- **Views:** `v_event_status`, `v_order_total`, `v_event_sales`, `v_customer_orders`
- **Functions:** `fn_zone_available(event_id, zone_id)`, `fn_order_total(order_id)`
- **Procedures:** `sp_register_customer`, `sp_issue_tickets`, `sp_place_order`, `sp_pay_order`, `sp_cancel_order`, `sp_expire_orders`, `sp_checkin_ticket`, `sp_event_sales_report`

---

## API (customer side)

Admin endpoints live under `/api/admin/...` and require the admin account.

| Method | URL | Purpose |
|---|---|---|
| POST | `/api/register`, `/api/login`, `/api/logout` | Register, log in, log out |
| GET | `/api/events`, `/api/events/{id}` | Event list and details |
| POST | `/api/orders` | Place an order |
| GET | `/api/orders/{id}` | Order details and seconds remaining |
| POST | `/api/orders/{id}/pay` | Pay |
| POST | `/api/orders/{id}/cancel` | Cancel |
| POST | `/api/orders/{id}/pay-qr` | Generate payment QR code |
| GET | `/api/my-orders`, `/api/my-tickets` | My orders and tickets |
| POST | `/api/checkin` | Check in a ticket (admin) |

---

## Getting Started

1. Install MySQL Server 8 (and MySQL Workbench if you like) and create a database named `mytickets`.
2. Run the scripts in `database/` in the order listed above.
3. Create a `.env` file with your DB connection (host `localhost`, port `3306`, user, password, database name) and the admin account. **Do not commit this file.**
4. Create a virtual environment and install dependencies:
   ```bash
   python -m venv venv
   source venv/bin/activate        # Windows: venv\Scripts\activate
   pip install -r requirements.txt
   ```
5. Run the backend (`python backend.py`) and open the printed local URL in your browser.

See `SETUP_GUIDE.md` for the full step-by-step guide.

---

## Team

**Group 2 — SIT24, CS311V (Introduction to Databases), Fall 2026**
Faculty of Information Technology, Tan Tao University

| Member | Student ID |
|---|---|
| Nguyễn Thế Vinh | 2402528 |
| Lê Thị Đoan Ngọc | 2402026 |

Instructor: Cao Tien Dung, PhD
