# Student Records System

A student records management application built with Node.js, Express, EJS and MongoDB Atlas. It runs in the browser or as a desktop app using Electron, and lets administrators manage student records securely, with search, export and an audit trail.

## Features
- Secure login with sessions and role-based access (admin)
- Add, view, edit and delete student records (CRUD)
- Search by name, student ID or course
- Sortable student list with pagination
- Export records to CSV
- Dashboard, user management and audit log
- Change password

## Tech stack
| Area | Technology |
|---|---|
| Backend | Node.js, Express |
| Database | MongoDB Atlas, Mongoose |
| Views | EJS templates, CSS, JavaScript |
| Desktop | Electron |
| Authentication | express-session, bcryptjs (password hashing) |
| Security | helmet (HTTP headers), express-rate-limit (brute-force protection) |
| Other | dotenv (configuration), method-override (edit and delete from forms) |

## Project structure
```
middleware/   authentication and role checks
models/       Mongoose schemas
routes/       application routes
views/        EJS pages
public/       CSS and client-side files
app.js        Express server
main.js       Electron desktop launcher
```

## Getting started
1. Clone the repository:
   `git clone https://github.com/uwasemedius-dev/student-records.git`
2. Go into the folder: `cd student-records`
3. Install dependencies: `npm install`
4. Copy `.env.example` to `.env` and fill in your own values (see below).
5. Run it either way:
   - **Web:** `npm start`, then open http://localhost:3000 in your browser
   - **Desktop:** `npm run desktop`

An internet connection is needed because the database is hosted on MongoDB Atlas.

## Environment variables
Create a `.env` file (never commit it) based on `.env.example`:

| Variable | Description |
|---|---|
| MONGODB_URI | MongoDB Atlas connection string |
| SESSION_SECRET | Long random string used to sign sessions |
| PORT | Port the server runs on (default 3000) |

## Security notes
- Passwords are hashed with bcrypt and never stored as plain text.
- Admin actions are protected by server-side role checks.
- Login attempts are rate limited.
- The Electron window runs with node integration disabled and context isolation on.
- Credentials are kept in `.env`, which is excluded from Git.

## Author
Uwase Medius, Bugema University
