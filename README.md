<h1 align="center">Tim (Timothé) Roma</h1>

<p align="center">
  <b>Software Engineering (Co-op) @ McGill University</b> · Backend-first full-stack &amp; test automation<br>
  I build services in <b>Go</b> and <b>Java</b>, put a <b>UI</b> on them, and write the tests that keep them honest.
</p>

<p align="center">
  <a href="https://linkedin.com/in/tim-roma/">LinkedIn</a> •
  <a href="mailto:timothe.roma@mail.mcgill.ca">Email</a> •
  <a href="https://github.com/Timber868?tab=repositories">Repositories</a> •
  <a href="#-contact">Contact</a>
</p>

<p align="center">
  <img alt="Go" src="https://img.shields.io/badge/Go-00ADD8?style=flat-square&logo=go&logoColor=white">
  <img alt="Java" src="https://img.shields.io/badge/Java-E76F00?style=flat-square&logo=openjdk&logoColor=white">
  <img alt="Python" src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white">
  <img alt="TypeScript" src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white">
  <img alt="C++" src="https://img.shields.io/badge/C%2B%2B-00599C?style=flat-square&logo=cplusplus&logoColor=white">
  <img alt="Spring Boot" src="https://img.shields.io/badge/Spring%20Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white">
  <img alt="Next.js" src="https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white">
  <img alt="Kubernetes" src="https://img.shields.io/badge/Kubernetes-326CE5?style=flat-square&logo=kubernetes&logoColor=white">
  <img alt="Playwright" src="https://img.shields.io/badge/Playwright-2EAD33?style=flat-square&logo=playwright&logoColor=white">
</p>

---

## 👋 About me

I'm a fourth-year Software Engineering student at McGill, graduating **May 2027**. I have shipped three
co-op terms so far: two full-stack terms at **Thales** (Spring Boot microservices, Go operator tooling)
and one in **QA automation at Fujitsu** (Python, pytest, Playwright). The thread running through all of
them is the same — take something manual, flaky, or blocked, and turn it into something automated and
verifiable.

Outside of work I lead McGill's Engineering Games software and robotics teams, and I build side projects
in Go, Next.js, and Python to try out ideas I don't get to at work.

- 🎓 **McGill University** — B.Eng. Software Engineering (Co-op), Aug 2022 – May 2027 · *One-Year Entrance Scholarship*
- 💼 **3 co-op terms:** Fujitsu (QA Automation) · Thales × 2 (Full-Stack)
- 🏆 Won the **Software Engineering competition at the Quebec Engineering Games three years running** (2024, 2025, 2026)
- 🤖 **Robotics Lead** on the McGill Machine team — *Partners' Choice Award*
- 🔭 Currently building the **ECSESS Games** competition platform in Go + Next.js
- 🧰 Comfortable across the stack: API design, relational & document databases, CI/CD, Kubernetes, and test automation

---

## 💼 Experience

### Fujitsu — QA Automation Engineer, Co-op
**May 2026 – Aug 2026** · `Python` `pytest` `Playwright` `WebSocket` `API / SDK / UI testing`

- Expanded automated test coverage of a core product service from **30% → 80%** of customer-facing
  scenarios, building API, SDK, and UI tests in Python with **pytest** and **Playwright**.
- Mapped the SDK's **WebSocket** command, response, event, and error surface, and used that map to
  root-cause failing tests and fix the underlying defects rather than mute them.
- Built a second automated test suite from scratch for another service, driven by SDK health checks and
  automated test reporting.
- Designed a test framework **and a mock** for an in-development API *before the product was ready* —
  letting QA start earlier and cutting idle wait time on the release.

> 🔒 This work lives in internal Fujitsu codebases, so there is no public repository to link.

### Thales — Full-Stack Software Engineer, Co-op · *Data Protection on Demand (DPoD)*
**May 2025 – Sep 2025** · `Java 17` `Spring Boot` `Kubernetes` `Helm` `GitLab CI` `SonarQube`

- Replaced a deprecated object-mapping library across **14 Spring Boot microservices**, unblocking the
  **Java 11 → Java 17** migration while preserving legacy behaviour behind a compatibility helper.
- Benchmarked **5 replacement options**, wrote up the Jira tickets, and coordinated the rollout across a
  **12-person team**.
- Validated every change through GitLab CI/CD and repeated Helm deployments to a dedicated integration
  namespace, testing artifacts end-to-end before promotion.
- Added tests for the helper logic and migration paths, then cleared the resulting build, namespace,
  runtime, and **SonarQube** findings to reduce release risk.

### Thales — Full-Stack Software Engineer, Co-op · *Luna Cloud HSM*
**Apr 2024 – Aug 2024** · `Go` `Bash` `Python` `GitLab CI`

- Redesigned a **Go** support tool to automate **8+ endpoint and security configuration checks**, so
  operators could reproduce client-reported failures directly from configuration input.
- Collapsed a multi-step, back-and-forth troubleshooting process into a **single automated workflow**,
  cutting resolution time for API endpoint and security-file issues by **2×**.
- Delivered **7 enhancements against an original scope of 2** (3.5×), including 4 self-initiated ones —
  timestamped diagnostics and retry logic that eliminated false error flags caused by network latency.
- Presented the redesigned tool to **55+ engineers, project owners, and stakeholders**.

---

## 🚀 Featured projects

| Project | Stack | What it is |
| --- | --- | --- |
| [**LockIn AI**](#lockin-ai--real-time-focus-detection) | Python · MediaPipe · YOLOv8 · React | Real-time webcam focus detection streamed live to a dashboard |
| [**ECSESS Games**](#ecsess-games--competition-platform-in-progress) | Go · chi · MongoDB · Next.js 16 | Competition platform: teams, event schedule, scoring |
| [**Draftline**](#draftline--sports-league-database-application-comp-421) | Java · JDBC · IBM DB2 | Sports-league management app over a normalized DB2 schema |
| [**RoomieRanks**](#roomieranks--roommate-accountability-app) | Go · Vue · MySQL | Roommate task assignment and accountability |
| [**Machine**](#mcgill-engineering-games--machine-robotics) | C++ · Arduino/VEX · Raspberry Pi | Competition robot control firmware |
| [**Game Store**](#e-commerce-game-store--ecse-321) | Spring Boot · Vue | Full-stack e-commerce store with a tested service layer |

### LockIn AI — real-time focus detection

🔗 **[Timber868/Lockin-Ai](https://github.com/Timber868/Lockin-Ai)** · *McHacks 2026* ·
`Python` `MediaPipe` `YOLOv8` `OpenCV` `React + Vite` `WebSocket`

A computer-vision app that watches your webcam and tells you — live — whether you are actually focused
on your work.

- Built the vision pipeline end to end: camera capture → frame normalization and face detection →
  extraction of facial landmarks, gaze direction, and head pose → focus-state classification.
- Streamed focus state and confidence scores to a React dashboard over a **WebSocket** server, so the UI
  reacts within a frame or two of the user looking away.
- Kept capture, preprocessing, inference, and transport as separate configurable modules — swapping the
  detector never touches the UI.
- Added a character reaction system that plays escalating video responses when focus drops, which is
  what made it land as a demo.

### ECSESS Games — competition platform *(in progress)*

🔗 **[Timber868/ecse-games-website](https://github.com/Timber868/ecse-games-website)** ·
`Go` `chi` `MongoDB Atlas` `Next.js 16` `React 19` `TypeScript` `Tailwind v4` `Clerk` `GitHub Actions`

The platform that runs the ECSESS Games: students sign up with a McGill email, join one of three program
teams, and earn points across timed competitions — execs create events and enter scores, and the
leaderboard tracks standings.

**My contributions:**

- Implemented the **events domain end to end** in the Go backend — model, repository, and full CRUD
  handlers behind a chi router backed by MongoDB.
- Built the **schedule tab** for both desktop and mobile in Next.js 16 / React 19 / TypeScript, including
  the responsive layout work and empty-state handling.
- Documented the architecture and contributor workflow so new team members can get productive without a
  walkthrough.
- Every pull request runs through a **GitHub Actions** pipeline: `gofmt`, `go vet`, and `go build` on the
  backend, lint and build on the frontend.

### Draftline — sports league database application (COMP 421)

🔗 **[Timber868/COMP421-Group-76](https://github.com/Timber868/COMP421-Group-76)** ·
`Java` `JDBC` `IBM DB2` `SQL` `Make`

A menu-driven Java application over a normalized **DB2** schema covering people, players, teams,
contracts, games, and goals.

- **Player lookup** disambiguates shared surnames, then joins profile, active and recent contracts,
  career goal count, and distinct games played into a single view.
- **Game creation** walks through league, home and away teams, date, stage, venue, and referees; enrolls
  every eligible player via a **stored procedure**; records goals; and awards standings points.
- **Contract signing** expires any overlapping active contract before inserting the new one, so a player
  can never hold two live contracts.
- Shipped with index tuning, a database connection smoke test, and a Makefile that resolves the DB2
  driver classpath on both Windows and Unix — `make run` just works.

### RoomieRanks — roommate accountability app

🔗 **[Timber868/RoomieRanks](https://github.com/Timber868/RoomieRanks)** · *McHacks 2025* ·
`Go` `Vue` `TypeScript` `MySQL`

A roommate task-assignment and review app that makes chores visible instead of a group-chat argument.

- Built complete user flows end to end — Vue pages wired to Go endpoints backed by MySQL.
- Structured the Go backend around interfaces and composition so features stayed modular and testable.
- Designed and iterated the relational data model (tables, relationships, constraints) to keep user and
  task data consistent.
- Debugged with focused SQL checks and endpoint-level tracing rather than guesswork.

### McGill Engineering Games — Machine (robotics)

🔗 **[Timber868/Machine-2026](https://github.com/Timber868/Machine-2026)** ·
`C++` `Arduino` `VEX` `Raspberry Pi` `Bluetooth`

Control firmware for the competition robots McGill fielded at the Quebec Engineering Games.

- Wrote and tuned control firmware for two competition robots — motor control, parameter tuning, and
  Bluetooth communication between controller and machine.
- Worked under hard build constraints against a fixed competition deadline, iterating fast:
  test → diagnose → adjust → validate.
- Led a **10+ person** team through planning and delivery, keeping the robot in a shippable state at
  every checkpoint. *(The 2025 codebase lives in the team's private organization.)*

### E-Commerce Game Store — ECSE 321

🔗 **[McGill-ECSE321-Fall2024/project-group-13](https://github.com/McGill-ECSE321-Fall2024/project-group-13)** ·
`Java` `Spring Boot` `Vue` `JUnit` `PostgreSQL`

A full-stack online game store built across a semester with a 6-person team.

- Owned the Game View frontend and contributed across the service and controller layers.
- Took point on unit testing, keeping the suite green and the codebase stable while features landed.

---

## 🏅 Leadership & awards

- **Robotics Lead — McGill Machine Team** *(Jan 2025 – Jan 2026)* — led a 10+ person team to deliver a
  competition robot under strict build constraints; earned the **Partners' Choice Award** for resilience
  and innovation.
- **Software Team — Quebec Engineering Games** *(Sep 2023 – Jan 2026)* — core member of a 7-person team
  that **won the Software Engineering competition three consecutive years (2024–2026)**, competing against
  12 universities in time-constrained, hackathon-style challenges.
- **Team Captain — McGill CS Games** *(Jan 2025 – May 2026)* — led the 11-member McGill delegation at
  CS Games 2025, coordinating logistics and scheduling so every member competed in at least two events;
  co-led the 2026 delegation.
- **One-Year Entrance Scholarship** — McGill University.

---

## 🧰 Skills & tools

| Area | Tools I have used hands-on |
| --- | --- |
| **Languages** | Go, Java, Python, C++, TypeScript / JavaScript, SQL, Bash |
| **Backend** | Spring Boot, chi, JDBC, REST APIs, WebSockets |
| **Frontend** | Next.js, React, Vue, Tailwind CSS, HTML/CSS |
| **Databases** | PostgreSQL, MySQL, MongoDB, IBM DB2 |
| **Testing & QA** | pytest, Playwright, JUnit, API/SDK/UI automation, mocks & test frameworks, SonarQube |
| **Cloud & DevOps** | Docker, Kubernetes, Helm, GitLab CI/CD, GitHub Actions |
| **Workflow** | Git, Jira, Agile/Scrum, AI-assisted development (Claude Code, Cursor, Copilot) |

---

## 📫 Contact

- **Email:** [timothe.roma@mail.mcgill.ca](mailto:timothe.roma@mail.mcgill.ca)
- **LinkedIn:** [linkedin.com/in/tim-roma](https://linkedin.com/in/tim-roma/)
- **GitHub:** [github.com/Timber868](https://github.com/Timber868)
- **Location:** Montreal, Quebec 🇨🇦

<p align="center"><i>Open to Summer 2027 software engineering internships.</i></p>
