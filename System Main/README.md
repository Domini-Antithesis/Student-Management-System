# System Main — Web Application

The Node.js/Express web application at the heart of the Student Management System. It renders the UI with EJS, handles admin and student authentication, and persists everything to MongoDB via Mongoose.

For the full project overview — architecture, both parts of the repo, and the test suite — see the [root README](../README.md). This document covers just this module.

## Tech stack

| Layer | Technology |
|---|---|
| Runtime / framework | Node.js + Express `4.21.2` |
| Database / ODM | MongoDB via Mongoose `8.10.1` |
| Views | EJS `3.1.10` |
| Auth & sessions | bcryptjs · express-session · connect-flash |
| Request parsing | body-parser |

## Structure

```text
System Main/
├── server.js          # entry point: DB connection, middleware, route wiring
├── package.json
├── models/            # Mongoose schemas
│   ├── User.js        # admin accounts (email + hashed password)
│   ├── Student.js     # student records
│   ├── Course.js      # course catalog
│   └── Marks.js       # marks per student/course
├── routes/            # Express routers
│   ├── auth.js        # register, admin login, student login, logout
│   ├── student.js     # student CRUD, search, listing
│   ├── courses.js     # course CRUD, assignment, student-facing view
│   └── marks.js       # marks entry, update, dashboards
├── views/             # EJS templates (admin + student pages)
├── public/            # static assets (css/, js/)
└── images/            # logo and background assets
```

## Getting started

**Prerequisites:** Node.js (LTS) and npm, plus a local MongoDB instance reachable at `mongodb://localhost:27017`.

```bash
# from the "System Main" folder
npm install
node server.js
```

The server starts on **http://localhost:3000** and connects to the `studentDB` database, creating it automatically on first write. There's no `start` script in `package.json` yet, so `node server.js` is currently the only way to run it.

## Authentication flows

| Role | Route | Credentials | Lands on |
|---|---|---|---|
| Admin | `/login` | Registered email + password, checked against a bcrypt hash | `/admin_main` |
| Student | `/login_norm` | Student ID + the four-digit year of their stored date of birth | `/norm_main` |

Registration (`/register`) requires a username, email, password, and date of birth. Passwords must be at least 8 characters and include at least one number; emails are format-validated both client-side and in the Mongoose schema.

## Routes

**Auth** (`routes/auth.js`)
- `GET/POST /login` — admin login
- `GET/POST /login_norm` — student login
- `GET/POST /register` — create an admin account
- `GET /norm_main` — student dashboard
- `GET /logout` — end the session

**Students** (`routes/student.js`)
- `GET /student/student_main` — searchable student list
- `GET/POST /student/add_student` — create a student
- `GET /student/search_student` — search by ID or name
- `GET/POST /student/edit_student/:id` — edit a student
- `POST /student/delete_student/:id` — delete a student
- `GET /student/list_student` — full list with each student's assigned courses

**Courses** (`routes/courses.js`)
- `GET /courses/courses_main` — list all courses
- `GET/POST /courses/add_course` — create a course
- `GET/POST /courses/assign_course` — assign a course to a student
- `GET /courses/search_course` — search courses
- `GET/POST /courses/edit_course/:id` — edit a course
- `POST /courses/delete_course/:id` — delete a course
- `GET /courses/course_norm` — courses assigned to the logged-in student

**Marks** (`routes/marks.js`)
- `GET /marks` — consolidated marks dashboard
- `GET/POST /marks/enter` — enter new marks
- `GET /marks/update` and `/marks/update/search` — find a student's marks
- `GET/POST /marks/update/edit/:studentID` — edit marks
- `GET /marks/marks_norm` — marks for the logged-in student

## Data models

| Model | Key fields |
|---|---|
| `User` | `username`, `email` (unique), `password` (hashed), `dob` |
| `Student` | `studentID` (unique), `name`, `dob`, `branch`, `courses[]` |
| `Course` | `courseCode` (unique), `courseName`, `description`, `credits`, `assignedTo[]` |
| `Marks` | `studentID`, `courseCode`, `mst` (max 30), `est` (max 40), `internal` (max 30), `total` (max 100) |

## Configuration notes

The following are currently hard-coded in `server.js` rather than read from the environment:

- MongoDB URI — `mongodb://localhost:27017/studentDB`
- Session secret — a literal placeholder string
- Port — `3000`, falling back to `process.env.PORT` if set

Moving these into `.env` (via `dotenv`) is the first thing to do before deploying this anywhere beyond a local machine.

## Testing

End-to-end tests for this app live in the sibling [`Automated Tests`](../Automated%20Tests/README.md) module. Start this server first — the tests drive the live UI at `http://127.0.0.1:3000/` and will fail immediately if nothing is listening there.
