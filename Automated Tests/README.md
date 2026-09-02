# Automated Tests — Selenium + TestNG Suite

End-to-end UI automation for the Student Management System. These tests drive a real Chrome browser against the running web app, feed it test data from an Excel workbook, and verify persisted records directly in MongoDB rather than trusting the UI alone.

For the full project overview — architecture, both parts of the repo, and the web app — see the [root README](../README.md). This document covers just the test suite.

## Tech stack

| Layer | Technology |
|---|---|
| Language | Java `17` |
| Browser automation | Selenium WebDriver `4.7.0` |
| Test framework | TestNG `7.11.0` |
| Test data | Apache POI `5.2.3` (reads/writes `TestResults.xlsx`) |
| DB verification | MongoDB Java Driver `4.8.2` |
| Build | Maven (`pom.xml`); Ant (`build.xml`) for the styled report |
| Logging | SLF4J + Log4j2 |

## Structure

```text
Automated Tests/
├── pom.xml                     # Maven dependencies and build config
├── build.xml                   # Ant task: generateReport (XSLT transform)
├── testng.xml                  # suite definition: login / student / admin groups
├── testng-results.xsl          # stylesheet used by the Ant report task
├── TestResults.xlsx            # data-driven test inputs + recorded results
├── src/
│   ├── main/java/utils/
│   │   ├── ExcelUtils.java     # read/write TestResults.xlsx
│   │   └── MongoDBUtils.java   # studentExists / courseExists lookups
│   └── test/java/tests/
│       ├── BaseTest.java       # shared Chrome setup and teardown
│       ├── HomePageTest.java, LoginTest.java, RegisterTest.java, StudentLoginTest.java
│       ├── Admin*Test.java     # admin CRUD and marks flows
│       └── Student*Test.java   # student dashboard flows
├── test-output/                 # TestNG-generated reports
└── testng-xslt/                 # styled HTML report output
```

## Prerequisites

| Requirement | Notes |
|---|---|
| Java JDK 17 | Matches `maven.compiler.release` in `pom.xml` |
| Maven 3.8+ | Runs the suite |
| Google Chrome | The browser under test |
| ChromeDriver | Version must match your installed Chrome |
| MongoDB | Running at `mongodb://localhost:27017` |
| The web app | Must already be running at `http://127.0.0.1:3000/` — see [`../System Main/README.md`](../System%20Main/README.md) |

## Configuration — update before running

A few paths are hard-coded to the original author's machine and need editing before the suite will run anywhere else:

| Setting | File | Current value |
|---|---|---|
| ChromeDriver path | `src/test/java/tests/BaseTest.java` | `C:\selenium webdriver\ChromeDriver\chromedriver-win64\chromedriver.exe` |
| App base URL | `src/test/java/tests/BaseTest.java` | `http://127.0.0.1:3000/` |
| Excel data file | Individual test classes, e.g. `LoginTest.java` | an absolute path under a specific Eclipse workspace |
| MongoDB connection | `src/main/java/utils/MongoDBUtils.java` | `mongodb://localhost:27017`, database `studentDB` |

## Running the tests

1. Start MongoDB.
2. Start the web app (see [`../System Main/README.md`](../System%20Main/README.md)).
3. From this folder, run:

```bash
mvn clean test
```

Maven picks up `testng.xml` and executes the full suite.

## Test suite and groups

Defined in [`testng.xml`](./testng.xml), tests are organized into three TestNG groups:

**`login`**
- `HomePageTest` — landing page
- `LoginTest` — admin login, data-driven from Excel
- `RegisterTest` — account registration
- `StudentLoginTest` — student login

**`student`**
- `StudentMainPageTest` — student dashboard
- `StudentCourseMainTest` — assigned-courses view
- `StudentMarksMainTest` — marks view

**`admin`**
- `AdminMainPageTest` — admin dashboard
- `AdminAddStudentTest`, `AdminListStudentTest`, `AdminSearchStudentTest`
- `AdminAddCourseTest`, `AdminAssignCourseTest`, `AdminSearchCourseTest`
- `AdminMarksMainTest`, `AdminEnterMarksTest`, `AdminUpdateMarksTest`

`BaseTest` handles Chrome setup and teardown for every class. A few other files — `FullTest`, `AdminStudentsTest`, `UpdateStudentTest`, `DeleteStudentTest` — are supporting or experimental classes not wired into `testng.xml`.

## How it works

```mermaid
flowchart LR
    A[TestResults.xlsx] -->|test data| B[TestNG test class]
    B -->|Selenium actions| C[Chrome]
    C -->|HTTP| D[System Main @ :3000]
    D --> E[(MongoDB)]
    B -->|direct query| E
    B --> F[TestNG XML/HTML report]
```

1. `ExcelUtils` loads test inputs from the workbook and writes the pass/fail result back into the same sheet.
2. Selenium performs the UI actions — logging in, adding a student, entering marks, and so on.
3. `MongoDBUtils` queries the database directly to confirm the action actually persisted, rather than trusting a success message in the UI.
4. TestNG aggregates everything into its standard reports.

## Reports

After a run:

| Report | Location |
|---|---|
| TestNG default | `test-output/index.html` |
| TestNG emailable summary | `test-output/emailable-report.html` |
| Styled XSLT report | `testng-xslt/index.html` |

The styled report isn't produced by `mvn test` itself. Regenerate it afterward with Ant:

```bash
ant generateReport
```

This transforms `test-output/testng-results.xml` with `testng-results.xsl` into `testng-xslt/`.

## Troubleshooting

| Symptom | Likely cause / fix |
|---|---|
| `SessionNotCreatedException` | ChromeDriver/Chrome version mismatch — update ChromeDriver to match your installed Chrome |
| Browser opens but every page fails | The web app isn't running at `http://127.0.0.1:3000/` |
| `FileNotFoundException` for the `.xlsx` file | The Excel path hard-coded in the test class doesn't exist on this machine — update it |
| MongoDB assertions fail | MongoDB isn't running, or `studentDB` doesn't have the expected data |
| A test can't find an element | The app's UI changed since the locator was written — update the locator in the affected test |
