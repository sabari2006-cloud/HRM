HRM Portal (React + Express). HR and Chairman login only; employees have no login.

Setup: In server run `cp .env.example .env`, `npm install`, `npm run seed`, `npm run dev`. In client run `npm install`, `npm run dev`. Open http://localhost:5173.

Demo HR: hr@demo.com / Hr@12345. Chairman: chairman@demo.com / Chair@12345.

Includes employee master, salary records, documents/OCR API, staff-child concession, leave records and Chairman approvals, disciplinary, achievements and exit records. Employee profiles remain after exit. Before production change passwords/JWT secret, use HTTPS, backups, audit logs and secure private document storage. OCR is a draft requiring HR verification.
