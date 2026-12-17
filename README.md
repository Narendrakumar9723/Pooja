# ShelfWise Smart Library

ShelfWise is a full library-management project for books, students, loans, returns, fines, reservations, reports, and reminders. It uses a local JSON database, so it runs without installing MySQL.

## Run locally

```powershell
cd "C:\Users\naren\OneDrive\ドキュメント\ChatGPT\AI Chat Box\library-management-system"
node server.js
```

Open `http://localhost:3001`.

## Demo sign-in

| Role | Email | Password |
| --- | --- | --- |
| Administrator | `admin@shelfwise.local` | `admin123` |
| Student | `ananya@shelfwise.local` | `student123` |

These are demonstration credentials only. The project stores them in `data/library.json`; use hashed passwords and session tokens before a real deployment.

## Included updates

- Admin and student login views with role-aware actions
- Student profile, borrowing history, and reservation history
- Book cover-image upload, barcode-style loan IDs, and scan/code return field
- Catalogue management for categories, authors, and publishers
- Issue/return workflow with availability checks, due dates, and automatic `₹2/day` late fines
- Fine-payment status and on-screen receipt
- Book reservations, waiting list, and availability notification records
- Reminder queue for email and WhatsApp messages in safe demo mode
- Dashboard, overdue report, popular-books report, CSV/Excel download, and PDF download
- Dark theme and English/Hindi navigation support
- Docker and Render deployment configuration

## Reports and reminders

CSV downloads can be opened in Microsoft Excel. The PDF endpoint generates a compact summary report without a third-party dependency.

`Queue reminders` deliberately creates **demo records only**. It does not send emails or WhatsApp messages. To connect a real provider, copy `.env.example` to `.env`, set `REMINDER_MODE=live`, add your SMTP and WhatsApp provider credentials, then implement the provider call in `server.js`. Do not place real credentials in Git.

## Deploy

### Docker

```powershell
docker build -t shelfwise-library .
docker run -p 3001:3001 shelfwise-library
```

### Render

`render.yaml` is included as a deployment starting point. Create a Render Web Service from this repository, then configure persistent storage before production use. The default JSON file is local to the container and is not durable on a redeploy.

## Main API routes

| Method | Endpoint | Purpose |
| --- | --- | --- |
| `POST` | `/api/auth/login` | Demo role login |
| `GET`, `POST` | `/api/books` | Books and cover data |
| `GET`, `POST` | `/api/members` | Members |
| `GET`, `POST` | `/api/issues` | Loans |
| `PATCH` | `/api/issues/:id/return` | Return and calculate fine |
| `PATCH` | `/api/issues/:id/pay-fine` | Mark fine paid and create receipt |
| `GET`, `POST` | `/api/reservations` | Waiting list |
| `GET` | `/api/reports`, `/api/reports.csv`, `/api/reports.pdf` | Reports and exports |
