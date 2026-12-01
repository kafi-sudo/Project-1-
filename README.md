# Student Management System (SMS)

Full-stack web application built according to the Project Proposal by **Abdullah Al-Kafi** (Roll: `841513`, Computer Science & Technology, 6th Semester, Session `2023-2024`, Barishal Polytechnic Institute).

## Architecture & Tech Stack
- **Presentation Layer**: React.js, TypeScript, HTML5, CSS3 (Vite)
- **Application Layer**: Node.js, Express.js, TypeScript, Zod validation, JWT authentication, RBAC middleware
- **Database Layer**: PostgreSQL 9-table schema (`users`, `students`, `teachers`, `departments`, `courses`, `semesters`, `attendance`, `exams`, `results`)
  - Uses external PostgreSQL automatically when `DATABASE_URL` is configured, and falls back to embedded PostgreSQL (`@electric-sql/pglite` persisted to `server/data/pgdata`) when running locally with zero setup.

## Demo Accounts
| Role | Email | Password |
| :--- | :--- | :--- |
| Admin | `admin@bpi.edu.bd` | `Admin@123` |
| Teacher | `rahman.cst@bpi.edu.bd` | `Teacher@123` |
| Student | `kafi.841513@bpi.edu.bd` | `Student@123` |

## Running Locally
```bash
# Development mode (API on :4000, Vite frontend on :5173)
npm run dev

# Production build & start (serves both API and built React app on :4000)
npm run build
npm start
```
