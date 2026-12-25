# Online Quiz Application

Desktop app for timed multiple-choice quizzes, built with JavaFX, JDBC and SQLite. Students take quizzes and review their results. Administrators manage quizzes, questions and students, and see performance statistics.

Advanced Java (CSE 309) course project, B.Tech CSE, SRM University AP, November 2026.

## Features
**Students:** register and log in, timed quizzes that submit themselves when time runs out, instant scoring, answer review, attempt history and result export.

**Administrators:** create and edit quizzes and questions, manage students, view analytics.

**Security:** passwords hashed with PBKDF2-HMAC-SHA256, prepared SQL statements, and screens restricted by role. No administrator password is stored in the code: the first run asks you to create one.

## Tech
Java 11, JavaFX 17, JDBC, SQLite, Maven. No Spring or ORM, so the core Java parts (collections, generics, threads, file I/O, exceptions) are visible in the code.

## Run it
You need JDK 11+ and Maven 3.6+. Maven downloads JavaFX.
```bash
mvn javafx:run     # start the app
mvn clean test     # run the self-checking test suites
mvn clean package  # build the jar
```

## Structure
```
view → controller → service → repository → SQLite
```

## More
[User guide](docs/USER_GUIDE.md) · [Developer guide](docs/DEVELOPER_GUIDE.md) · [Database design](docs/DATABASE_DESIGN.md) · [Testing report](docs/TESTING_REPORT.md) · [Project report](docs/PROJECT_REPORT.md) · [Syllabus mapping](docs/ADVANCED_JAVA_SYLLABUS_MAPPING.md)
