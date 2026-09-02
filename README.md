# Student Management System

**A full-stack student records platform, paired with a complete Selenium/TestNG regression suite that proves every flow actually works.**

Student Management System is a two-part repository. [`System Main/`](./System%20Main) is a Node.js, Express, and MongoDB web application that gives an institution's admin staff a single place to manage students, courses, and marks, and gives each student their own login to check what they're enrolled in and how they scored. [`Automated Tests/`](./Automated%20Tests) is an independent Java test suite that drives a real Chrome browser against the running app, feeds it data from an Excel workbook, and cross-checks the results directly against MongoDB — so the app's behavior is verified end to end, not just eyeballed.

<p align="left">
  <img alt="Node.js" src="https://img.shields.io/badge/Node.js-runtime-339933?logo=nodedotjs&logoColor=white">
  <img alt="Express" src="https://img.shields.io/badge/Express-4.21-000000?logo=express&logoColor=white">
  <img alt="MongoDB" src="https://img.shields.io/badge/MongoDB-database-47A248?logo=mongodb&logoColor=white">
  <img alt="EJS" src="https://img.shields.io/badge/EJS-views-B4CA65?logo=ejs&logoColor=white">
  <img alt="Java" src="https://img.shields.io/badge/Java-17-ED8B00?logo=openjdk&logoColor=white">
  <img alt="Selenium" src="https://img.shields.io/badge/Selenium-4.7-43B02A?logo=selenium&logoColor=white">
  <img alt="TestNG" src="https://img.shields.io/badge/TestNG-7.11-orange">
  <img alt="Maven" src="https://img.shields.io/badge/Maven-build-C71A36?logo=apachemaven&logoColor=white">
</p>

---

## Table of contents

- [Why](#why)
- [Features](#features)
- [Architecture](#architecture)
  - [System overview](#system-overview)
  - [Automated test flow](#automated-test-flow)
  - [Data model](#data-model)
- [Tech stack](#tech-stack)
- [Project structure](#project-structure)
- [Before you start](#before-you-start)
- [Installation](#installation)
- [Using the application](#using-the-application)
- [Running the automated tests](#running-the-automated-tests)
- [Test reports](#test-reports)
- [Configuration](#configuration)
- [Known limitations](#known-limitations)
- [Roadmap](#roadmap)
- [Contributing](#contributing)
- [License](#license)
- [Acknowledgments](#acknowledgments)

---

## Why

Every institution running student records off a spreadsheet eventually hits the same wall: no login separation between staff and students, no single source of truth for who's enrolled in what, and no way to know a change to the "add student" form didn't quietly break "assign course" three screens away. Student Management System solves the first two with a small, purpose-built web app instead of a spreadsheet — admins get full CRUD over students, courses, and marks, and students get a read-only view scoped to their own record. It solves the third with a Selenium suite that exercises the same flows a real user would, so a regression shows up in a test report instead of in production.

## Features

**Administrator**
- Registration and login with bcrypt-hashed passwords and email format validation.
- Full student management — add, edit, delete, search by ID or name, and list every student with their assigned courses.
- Full course management — add, edit, delete, search, and assign a course to one or more students.
- Marks entry and updates per student/course, tracking mid-semester (MST), end-semester (EST), and internal components alongside the total.
- A consolidated marks dashboard sorted by student ID for a quick institution-wide view.

**Student**
- A separate, lightweight login using just a student ID — no password to register or remember.
- A dashboard scoped to their own record: the courses they're assigned to and the marks and credits earned in each.

**Quality engineering**
- An independent Selenium/TestNG suite covering every major admin and student flow, organized into `login`, `student`, and `admin` groups that can be run together or in isolation.
- Data-driven test cases fed from an Excel workbook via Apache POI, rather than hard-coded inline values.
- Assertions that go past the UI — the suite queries MongoDB directly to confirm a submitted form actually persisted the expected record.
- TestNG's default HTML/XML reports plus a styled XSLT report generated via an Ant task, for a more readable pass/fail summary.

## Architecture

### System overview

```mermaid
flowchart LR
    subgraph Browser
        UI[EJS-rendered pages]
    end

    subgraph App["System Main — Express app :3000"]
        AUTH[auth routes]
        STU[student routes]
        CRS[courses routes]
        MRK[marks routes]
    end

    subgraph Mongo["MongoDB — studentDB"]
        U[(users)]
        S[(students)]
        C[(courses)]
        M[(marks)]
    end

    subgraph Suite["Automated Tests — Java"]
        SEL[Selenium WebDriver]
        XLS[Excel test data]
        VER[MongoDB verifier]
    end

    UI -->|session cookie| AUTH
    UI --> STU & CRS & MRK
    AUTH --> U
    STU --> S
    CRS --> C
    MRK --> M

    SEL -->|drives| UI
    XLS -->|feeds| SEL
    VER -->|asserts on| Mongo
```

A request flows straight through: the browser posts a form, an Express route validates it and calls a Mongoose model, MongoDB persists the change, and the same route re-renders the relevant EJS view. There's no API layer or client-side framework in between — the server renders every page.

### Automated test flow

```mermaid
flowchart LR
    A[TestResults.xlsx] -->|row per test case| B[TestNG test class]
    B -->|Selenium actions| C[Chrome browser]
    C -->|HTTP| D[System Main @ :3000]
    D --> E[(MongoDB)]
    B -->|direct query| E
    B --> F[TestNG XML/HTML report]
    F --> G[Ant XSLT transform]
    G --> H[Styled HTML report]
```

Each test class extends a shared `BaseTest` that launches Chrome and navigates to the running app before the test body executes, and tears the driver down afterward. Login-style tests such as `LoginTest` read expected inputs and outcomes from `TestResults.xlsx` row by row and write the actual result back into the same sheet, so a single spreadsheet doubles as both test data and a run log.

### Data model

MongoDB (`studentDB`) holds four collections, each backed by a Mongoose schema:

| Collection | Key fields | Notes |
|---|---|---|
| `users` | `username`, `email` (unique), `password` (bcrypt hash), `dob`, `createdAt` | Admin accounts; email is format-validated at the schema level |
| `students` | `studentID` (unique), `name`, `dob`, `branch`, `courses[]` | Student login uses `studentID` directly, with the DOB year as the password |
| `courses` | `courseCode` (unique), `courseName`, `description`, `credits`, `assignedTo[]` | `assignedTo` stores the assigned students' Mongo `_id`s as strings |
| `marks` | `studentID`, `courseCode`, `mst` (max 30), `est` (max 40), `internal` (max 30), `total` (max 100) | One document per student/course pair, created automatically when a course is assigned or a student is added to an already-assigned course |

## Tech stack

| Layer | Technology |
|---|---|
| Web framework | [Express](https://expressjs.com) `4.21` |
| Database / ODM | [MongoDB](https://www.mongodb.com) via [Mongoose](https://mongoosejs.com) `8.10` |
| Server-rendered views | [EJS](https://ejs.co) `3.1` |
| Auth & sessions | bcryptjs · express-session · connect-flash |
| Test language | Java `17` |
| Browser automation | [Selenium WebDriver](https://www.selenium.dev) `4.7` |
| Test framework | [TestNG](https://testng.org) `7.11` |
| Test data | [Apache POI](https://poi.apache.org) `5.2` (Excel) |
| Test DB verification | MongoDB Java Driver `4.8` |
| Build tooling | Maven (tests) · Ant (report XSLT transform) |

## Project structure

```text
Student Management System/
├── README.md                    # this file
├── System Main/                 # the web application
│   ├── server.js                # entry point, middleware, session/flash setup
│   ├── package.json
│   ├── models/                  # Mongoose schemas
│   │   ├── User.js
│   │   ├── Student.js
│   │   ├── Course.js
│   │   └── Marks.js
│   ├── routes/                  # Express routers
│   │   ├── auth.js              # register / admin login / student login / logout
│   │   ├── student.js           # student CRUD, search, listing
│   │   ├── courses.js           # course CRUD, assignment, student-facing view
│   │   └── marks.js             # marks entry, update, dashboards
│   ├── views/                   # EJS templates (admin + student pages)
│   ├── public/                  # static CSS and client-side JS
│   └── images/                  # logo and background assets
└── Automated Tests/             # the Selenium/TestNG suite
    ├── pom.xml                  # Maven dependencies and build config
    ├── build.xml                # Ant task that renders the XSLT report
    ├── testng.xml               # suite definition: login / student / admin groups
    ├── testng-results.xsl       # stylesheet used by the Ant report task
    ├── TestResults.xlsx         # data-driven test inputs + recorded results
    └── src/
        ├── main/java/utils/
        │   ├── ExcelUtils.java      # read/write TestResults.xlsx
        │   └── MongoDBUtils.java    # studentExists / courseExists lookups
        └── test/java/tests/
            ├── BaseTest.java        # shared Chrome setup/teardown
            ├── HomePageTest.java, LoginTest.java, RegisterTest.java, StudentLoginTest.java
            ├── Admin*Test.java      # admin CRUD and marks flows
            └── Student*Test.java    # student dashboard flows
```

## Before you start

| Requirement | Notes |
|---|---|
| [Node.js](https://nodejs.org/) 16+ and npm | Runs `System Main`. |
| [MongoDB](https://www.mongodb.com/try/download/community) 5.0+ | A local instance listening on `mongodb://localhost:27017`; both the app and the tests depend on it. |
| [Java JDK 17](https://adoptium.net/) | Matches `maven.compiler.release` in `Automated Tests/pom.xml`. |
| [Apache Maven](https://maven.apache.org/) 3.8+ | Builds and runs the test suite. |
| [Google Chrome](https://www.google.com/chrome/) + a matching [ChromeDriver](https://chromedriver.chromium.org/) | The version of ChromeDriver must match your installed Chrome, or Selenium refuses to start a session. |

## Installation

### Step 1 — Clone the repository

```bash
git clone https://github.com/Domini-Antithesis/Student-Management-System.git
cd "Student-Management-System"
```

### Step 2 — Start MongoDB

Make sure a local MongoDB instance is running and reachable at `mongodb://localhost:27017`. The app connects to it on startup and creates the `studentDB` database automatically on first write — there's no migration or seed script to run first.

### Step 3 — Install and run the web app

```bash
cd "System Main"
npm install
node server.js
```

The server starts on **http://localhost:3000**. `npm install` has to finish before the first run — the folder ships without `node_modules`.

### Step 4 — Run the automated tests (optional)

With the app from Step 3 still running, in a separate terminal:

```bash
cd "Automated Tests"
mvn clean test
```

See [Configuration](#configuration) first — a couple of paths in the test suite are hard-coded to a specific machine and need updating before this will pass.

## Using the application

The landing page at `/` offers **Login** and **Register**, and links through to a separate student login.

**As an administrator**
1. Register an account with a username, email, password, and date of birth. Passwords must be at least 8 characters and contain at least one number.
2. Log in at `/login` with that email and password — you land on the admin dashboard.
3. From there, manage students at `/student/student_main`, courses at `/courses/courses_main`, and marks at `/marks`.

**As a student**
1. Go to `/login_norm` and sign in with your student ID and the four-digit year of your date of birth as the password.
2. You land on `/norm_main`, from which you can view your assigned courses (`/courses/course_norm`) and your marks (`/marks/marks_norm`).

## Running the automated tests

The suite is defined in [`testng.xml`](./Automated%20Tests/testng.xml) and organized into three TestNG groups:

- **`login`** — home page, admin login (data-driven from Excel), registration, student login.
- **`student`** — student dashboard, assigned-courses view, marks view.
- **`admin`** — student add/list/search, course add/assign/search, marks entry and update.

Run the whole suite with:

```bash
cd "Automated Tests"
mvn clean test
```

Both the web app and MongoDB must already be running — the tests drive the live UI at `http://127.0.0.1:3000/` and query MongoDB directly rather than mocking either.

## Test reports

A run produces three report artifacts:

| Report | Location |
|---|---|
| TestNG default report | `Automated Tests/test-output/index.html` |
| TestNG emailable summary | `Automated Tests/test-output/emailable-report.html` |
| Styled XSLT report | `Automated Tests/testng-xslt/index.html` |

The styled report isn't regenerated by `mvn test` itself — after a run, regenerate it with:

```bash
cd "Automated Tests"
ant generateReport
```

## Configuration

Nothing in this project reads from environment variables yet — the following values are hard-coded and need editing directly in source before the app or the tests will work on a machine other than the one they were written on:

| Setting | Location | Current value |
|---|---|---|
| Server port | `System Main/server.js` | `3000` (or `process.env.PORT` if set) |
| MongoDB URI | `System Main/server.js` | `mongodb://localhost:27017/studentDB` |
| Session secret | `System Main/server.js` | a literal placeholder string |
| ChromeDriver path | `Automated Tests/src/test/java/tests/BaseTest.java` | `C:\selenium webdriver\ChromeDriver\chromedriver-win64\chromedriver.exe` |
| App base URL (tests) | `Automated Tests/src/test/java/tests/BaseTest.java` | `http://127.0.0.1:3000/` |
| Excel test data path | Individual test classes, e.g. `LoginTest.java` | an absolute path under a specific Eclipse workspace |

## Known limitations

This is an academic build, and it's worth being upfront about what it hasn't hardened yet:

- **Student passwords are their birth year.** `login_norm` accepts the four-digit year from a student's stored `dob` as their password — anyone who knows or guesses a student's birth year and ID can log in as them. This is convenient for a course project but not something to carry into a real deployment.
- **The session secret and MongoDB URI are literal strings in `server.js`**, not environment variables, so they end up in source control.
- **No CSRF protection, rate limiting, or server-side authorization middleware on most routes.** A handful of routes check `req.session.user`; several student/course/marks routes do not, and rely entirely on the UI not linking to them.
- **The Selenium suite hard-codes a Windows ChromeDriver path and an absolute Excel file path** tied to the original author's machine (see [Configuration](#configuration)), so a fresh clone needs both edited before `mvn test` will run.

## Roadmap

- [ ] Move configuration (Mongo URI, session secret, ChromeDriver path, Excel path) into environment variables / a config file.
- [ ] Add authentication middleware consistently across all student, course, and marks routes.
- [ ] Replace the birth-year student password with a proper credential.
- [ ] Add a CI workflow that starts MongoDB and the app, then runs the Selenium suite headlessly.
- [ ] Containerize the app and MongoDB with Docker Compose for a one-command local setup.

## Contributing

1. Fork the repository.
2. Create a feature branch: `git checkout -b feature/my-feature`.
3. Commit your changes with a clear message.
4. Push the branch and open a pull request.

If you change a UI flow in `System Main`, update or add the matching test in `Automated Tests` in the same pull request — the two are meant to stay in lockstep.

## License

No `LICENSE` file is currently included. `System Main/package.json` declares the ISC license, but that alone isn't a substitute for a repository-level license file — add one if you intend for others to reuse this code.

## Acknowledgments

- Built as a combined full-stack development and test-automation project.
- UI branding includes the Thapar Institute of Engineering & Technology logo, used in an academic context.
- Built on Express, Mongoose, EJS, Selenium, TestNG, Apache POI, and the MongoDB Java Driver.
