<h1 align="center">Tim (Timothé) Roma</h1>
 
<p align="center">
  <b>Software Engineering (Co-op) student at McGill University</b><br>
  I mostly do backend work in Go and Java, and I care a lot about testing.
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
 
Hi, I'm Tim. I'm in my last year of Software Engineering at McGill and I graduate in May 2027.
 
I've done four co-op terms so far. Most recently I was a backend intern at **SwiftConnect**, working on Go
microservices with Kafka and PostgreSQL. Before that I did QA automation at **Fujitsu** with Python,
pytest and Playwright, and two full-stack terms at **Thales**, one on Spring Boot microservices and one
on a support tool written in Go. A lot of my favourite work across those jobs has been taking a slow or
manual process and automating it, or digging into a bug until I understand exactly why it happens.
 
Outside of work, I've been on McGill's Engineering Games software team for a few years and led the
robotics team, and I like building side projects in Go, Next.js and Python.
 
- 🎓 B.Eng. Software Engineering (Co-op) at McGill, Aug 2022 to May 2027, with a One-Year Entrance Scholarship
- 💼 Co-ops at SwiftConnect (backend), Fujitsu (QA automation) and Thales (full-stack, twice)
- 🏆 Our team won the Software Engineering competition at the Quebec Engineering Games three years in a row (2024, 2025 and 2026)
- 🤖 I was Robotics Lead on the McGill Machine team, and we won the Partners' Choice Award
- 🔭 Right now I'm building Plus-Value, a site that tracks the finances and transfers of Ligue 1 clubs, starting with Olympique Lyonnais
 
---
 
## 💼 Experience
 
### SwiftConnect: Backend Engineering Co-op, Access Team
**Sep 2026 to Dec 2026** · `Go` `Kafka` `PostgreSQL` `Docker` `Jira`
 
- Fixed a bug where one Go service was sending more data in a single **Kafka** message than Kafka allows.
  Because of constraints on the sending side, I added pagination on the receiving service so the data
  arrives reliably again.
- Then made that endpoint much faster. Requests with certain filters went from about **2 minutes to
  10 seconds**.
- Closed **15 Jira tickets** over the term, 13 of them refactors in our Go and **PostgreSQL** services.
- Wrote unit tests for my changes and worked with QA to reproduce bugs and confirm the fixes.
 
> 🔒 This work lives in internal SwiftConnect codebases, so there is no public repository to link.
 
### Fujitsu: QA Automation Engineer, Co-op
**May 2026 to Aug 2026** · `Python` `pytest` `Playwright` `WebSocket`
 
- Raised automated test coverage on a core product service from **30% to 80%** of customer-facing
  scenarios, with API, SDK and UI tests written in **pytest** and **Playwright**.
- Mapped out every command, response, event and error in the SDK's **WebSocket** interface. I used that
  map to track down why tests were failing and get the real defects fixed, instead of just skipping the
  tests.
- Built a second test suite from scratch for another service, using SDK health checks and automatic
  test reports.
- Wrote a test framework and a mock for an API that was still being built, so QA could start testing
  before the product was ready.
 
> 🔒 This work lives in internal Fujitsu codebases, so there is no public repository to link.
 
### Thales: Full-Stack Software Engineer, Co-op, DPoD Team
**May 2025 to Sep 2025** · `Java 17` `Spring Boot` `Kubernetes` `Helm` `GitLab CI` `SonarQube`
 
- Replaced a deprecated object-mapping library in **14 Spring Boot microservices**, which was the main
  thing blocking the move from **Java 11 to Java 17**. I kept the old behaviour working through a small
  compatibility helper.
- Compared **5 possible replacements**, wrote the Jira tickets and coordinated the rollout with a
  **12-person team**.
- Tested every change through GitLab CI/CD and deployed it with Helm to an integration environment
  before it went any further.
- Added tests for the helper and the migration paths, then fixed the build, deployment, runtime and
  **SonarQube** issues that came up.
 
> 🔒 This work lives in internal Thales codebases, so there is no public repository to link.
 
### Thales: Full-Stack Software Engineer, Co-op, Luna Cloud HSM Team
**Apr 2024 to Aug 2024** · `Go` `Bash` `Python` `GitLab CI`
 
- Redesigned a **Go** support tool so it runs **8+ endpoint and security configuration checks**
  automatically. Operators could then reproduce a client's problem straight from their configuration.
- Replaced a slow back-and-forth troubleshooting process with one automated step, which cut the time to
  resolve those issues **in half**.
- I was given 2 tasks and ended up delivering **7 improvements**. Four of them were my own ideas, like
  timestamped diagnostics and retry logic so network lag stopped causing false errors.
- Presented the new tool to **55+ engineers, project owners and stakeholders**.
 
> 🔒 This work lives in internal Thales codebases, so there is no public repository to link.
 
---
 
## 🚀 Featured projects
 
| Project | Stack | What it is |
| --- | --- | --- |
| [**Plus-Value**](#plus-value-in-progress) | TypeScript, Express, MongoDB, Next.js | Tracks Ligue 1 club finances and transfers |
| [**LockIn AI**](#lockin-ai) | Python, MediaPipe, YOLOv8, React | Uses your webcam to tell whether you're focused |
| [**ECSE Games**](#ecse-games) | Go, chi, MongoDB, Next.js | Website that runs the ECSE Games competition |
| [**Draftline**](#draftline-comp-421) | Java, JDBC, IBM DB2 | Database app for running a sports league |
| [**RoomieRanks**](#roomieranks) | Go, Vue, MySQL | Splits up chores between roommates |
| [**Machine**](#mcgill-engineering-games-machine) | C++, Arduino, VEX, Raspberry Pi | Firmware for our competition robots |
| [**Game Store**](#game-store-ecse-321) | Spring Boot, Vue | Full-stack online game store |
 
### Plus-Value (in progress)
 
🔒 *Private repository* ·
`TypeScript` `Express` `MongoDB Atlas` `Mongoose` `DuckDB` `Next.js` `GitHub Actions`
 
This is my current side project. It's a website that tracks how Ligue 1 clubs spend and earn money on
transfers, starting with Olympique Lyonnais. I've followed French football for a long time and always
wanted a clean place to see the numbers.
 
- The first version will be a public dashboard with each player's market value over time, the return on
  each transfer, and the total value of the squad.
- I built an ETL pipeline that loads public Transfermarkt data into a DuckDB staging layer, then maps it
  into MongoDB with Mongoose models for clubs, players, seasons, transfers and market values.
- The backend is Express with TypeScript, the frontend is Next.js, and GitHub Actions handles CI/CD.
- Later, I want to compare player salaries to players of similar value in other leagues, adjust transfer
  returns for inflation, and write my own crawler so the market values are always up to date.
 
### LockIn AI
 
🔗 **[Timber868/Lockin-Ai](https://github.com/Timber868/Lockin-Ai)** · *McHacks 2026* ·
`Python` `MediaPipe` `YOLOv8` `OpenCV` `React + Vite` `WebSocket`
 
We built this at McHacks. It watches your webcam and tells you in real time whether you're actually
focused on your work.
 
- I built the vision pipeline. It grabs frames from the camera, finds your face, works out where you're
  looking and how your head is turned, and decides whether you're focused.
- The result is sent to a React dashboard over a **WebSocket**, so the screen updates almost as soon as
  you look away.
- Each step of the pipeline is its own module, so we could swap out the detection model without touching
  the frontend.
- We also added a character that reacts with more and more dramatic videos the longer you stay
  distracted. That was what people remembered from the demo.
 
### ECSE Games
 
🔗 **[raphaelvermeil/ECSEGAMES](https://github.com/raphaelvermeil/ECSEGAMES)** ·
`Go` `chi` `MongoDB Atlas` `Next.js 16` `React 19` `TypeScript` `Tailwind v4` `Clerk` `GitHub Actions`
 
This is the website for the ECSE Games. I worked on it until September 2026. Students sign up with their McGill email and join one of three
program teams. Execs create events and enter scores, and the leaderboard keeps track of who's winning.
 
**What I worked on:**
 
- The whole events feature in the Go backend, including the model, the database layer and the API
  routes, using chi and MongoDB.
- The schedule page on both desktop and mobile, in Next.js, React and TypeScript.
- Documentation of the architecture and the contribution process, so new team members can get set up
  on their own.
- The project also has a **GitHub Actions** pipeline that checks formatting and builds both the backend
  and frontend on every pull request.
 
### Draftline (COMP 421)
 
🔗 **[Timber868/COMP421-Group-76](https://github.com/Timber868/COMP421-Group-76)** ·
`Java` `JDBC` `IBM DB2` `SQL` `Make`
 
A menu-based Java app for managing a sports league, built on a **DB2** database with players, teams,
contracts, games and goals.
 
- **Player lookup** asks you to pick the right player when several share a last name, then shows their
  profile, contracts, career goals and games played in one place.
- **Game creation** walks you through setting up a game, adds every eligible player using a **stored
  procedure**, records the goals and updates the standings.
- **Contract signing** ends any overlapping contract first, so a player can never have two active
  contracts at once.
- We also added indexes, a quick database connection test and a Makefile that works on both Windows
  and Unix.
 
### RoomieRanks
 
🔗 **[Timber868/RoomieRanks](https://github.com/Timber868/RoomieRanks)** · *McHacks 2025* ·
`Go` `Vue` `TypeScript` `MySQL`
 
Another McHacks project. It assigns chores to roommates and lets them review each other, so it's clear
who's actually doing their share.
 
- Built full features from the Vue pages down to the Go endpoints and the MySQL database.
- Organized the Go backend around interfaces so each part was easy to test and extend.
- Designed the database tables and constraints so user and task data stayed consistent.
 
### McGill Engineering Games: Machine
 
🔗 **[Timber868/Machine-2026](https://github.com/Timber868/Machine-2026)** ·
`C++` `Arduino` `VEX` `Raspberry Pi` `Bluetooth`
 
The code for the robots McGill brought to the Quebec Engineering Games.
 
- Wrote and tuned the firmware for two robots, including motor control and the Bluetooth link between
  the controller and the robot.
- We had strict build rules and a hard deadline, so we tested and fixed things quickly in short loops.
- I led a team of more than 10 people and made sure we always had a robot that worked at each
  checkpoint. (The 2025 code is in the team's private organization.)
 
### Game Store (ECSE 321)
 
🔗 **[McGill-ECSE321-Fall2024/project-group-13](https://github.com/McGill-ECSE321-Fall2024/project-group-13)** ·
`Java` `Spring Boot` `Vue` `JUnit` `PostgreSQL`
 
An online game store we built over a semester as a team of six.
 
- I built the game view page and worked on the service and controller layers.
- I was in charge of unit testing and kept the tests passing as new features were added.
 
---
 
## 🏅 Leadership & awards
 
- **Robotics Lead, McGill Machine Team** *(Jan 2025 to Jan 2026)*: I led a team of 10+ people to build a
  competition robot under strict rules, and we won the **Partners' Choice Award** for resilience and
  innovation.
- **Software Team, Quebec Engineering Games** *(Sep 2023 to Jan 2026)*: I was part of a 7-person team
  that **won the Software Engineering competition three years in a row (2024 to 2026)** against 12
  other universities.
- **Team Captain, McGill CS Games** *(Jan 2025 to May 2027)*: I led McGill's 11-person delegation at CS
  Games 2025 and organized the schedule so everyone competed in at least two events. I co-led the team
  in 2026, and I'm still captain through May 2027.
- **One-Year Entrance Scholarship**, McGill University.
 
---
 
## 🧰 Skills & tools
 
| Area | Tools I've used |
| --- | --- |
| **Languages** | Go, Java, Python, C++, TypeScript/JavaScript, SQL, Bash |
| **Backend** | Spring Boot, chi, JDBC, REST APIs, WebSockets |
| **Frontend** | Next.js, React, Vue, Tailwind CSS, HTML/CSS |
| **Databases** | PostgreSQL, MySQL, MongoDB, IBM DB2 |
| **Testing & QA** | pytest, Playwright, JUnit, mocks, SonarQube |
| **Cloud & DevOps** | Docker, Kafka, Kubernetes, Helm, GitLab CI/CD, GitHub Actions |
| **Workflow** | Git, Jira, Confluence, Agile/Scrum, AI coding tools (Claude Code, Cursor, Copilot) |
 
---
 
## 📫 Contact
 
- **Email:** [timothe.roma@mail.mcgill.ca](mailto:timothe.roma@mail.mcgill.ca)
- **LinkedIn:** [linkedin.com/in/tim-roma](https://linkedin.com/in/tim-roma/)
- **GitHub:** [github.com/Timber868](https://github.com/Timber868)
- **Location:** Montreal, Quebec 🇨🇦
 
<p align="center"><i>Open to Summer 2027 software engineering internships.</i></p>
 
