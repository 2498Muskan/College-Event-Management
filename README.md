<<<<<<< HEAD
# Campusly — Campus Event Management System
A responsive full-stack campus event system built with **React + Vite**, **Node.js + Express**, and **MySQL**.

## Features
**Students:** create an account, sign in, browse/search/filter events, view event details, register, view My Registrations, and cancel registrations. The API prevents duplicate registrations, full-event registrations, and registration after the deadline.

**Faculty:** sign in, create/edit/delete events, view registered students, and export registrants as CSV. Event capacity cannot be reduced below the number already registered.

**Design:** responsive campus dashboard, event cards, category chips, event details, modals, mobile navigation and polished lavender/mint/cream visual styling. Demo event cards are available before the backend is connected.

## Requirements
Node.js 20+ recommended, npm, and MySQL 8+ (or compatible MariaDB).

## 1. Create database
Start MySQL, open a terminal in the project root, then run:
```bash
mysql -u root -p < database/schema.sql
```
Or execute `database/schema.sql` in MySQL Workbench. It creates the database, tables, and sample events.

## 2. Start backend
```bash
cd server
```
Copy `.env.example` to `.env` and edit `DB_USER`, `DB_PASSWORD`, and `JWT_SECRET` for your machine. In Windows PowerShell, copy it with `Copy-Item .env.example .env`.

Then:
```bash
npm install
npm run seed:faculty
npm run dev
```
API: `http://localhost:5000/api` — health check: `http://localhost:5000/api/health`.

Example seeded faculty login (change before using outside a local demo):
- Email: `faculty@campusly.edu`
- Password: `Campusly@123`

The seeding command reads `SEED_FACULTY_EMAIL` and `SEED_FACULTY_PASSWORD` from `server/.env`. Faculty accounts are not publicly self-registered; only student accounts can use the registration form.

## 3. Start React frontend
Open a second terminal:
```bash
cd client
```
Copy `.env.example` to `.env` (PowerShell: `Copy-Item .env.example .env`), then:
```bash
npm install
npm run dev
```
Open the Vite URL, usually `http://localhost:5173`.

## 4. Quick demo checklist
1. Visit the frontend and browse event cards.
2. Sign up as a student, open an event, and register.
3. Open **My registrations**, then try cancelling the registration.
4. Sign out and sign in using the seeded faculty credentials.
5. Open **Manage events** to create/edit/delete events and view/export registrants.
6. Verify API health at `/api/health`.

## API endpoints
- `POST /api/auth/register` — student registration
- `POST /api/auth/login` — login
- `GET /api/events` and `GET /api/events/:id` — event discovery/details
- `POST /api/events`, `PUT /api/events/:id`, `DELETE /api/events/:id` — faculty event CRUD
- `GET /api/events/:id/registrations` — faculty registrant list
- `GET /api/registrations/mine` — student registrations
- `POST /api/events/:id/register` and `DELETE /api/events/:id/register` — registration/cancellation

## Notes
This is a local college-project starter, not a production deployment. For production, use HTTPS, rate limiting, stronger account lifecycle controls, audit logging, and deployment-specific secret management. Image links require an internet connection; the app's layout and demo event cards still render without API data.
=======
# College-Event-Management
>>>>>>> 2236895e735cd88d52daffb94d72244c48dba6db
