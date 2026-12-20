<p align="center">
  <img src="./docs/screenshots/subsify_round_logo.png" alt="Subsify logo" width="120" />
</p>

<h1 align="center">Subsify</h1>

<p align="center">
  <b>All your digital subscriptions in one place.</b><br />
  Track what you pay, get renewal reminders and see where your money goes every month.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Java-11-ED8B00?logo=openjdk&logoColor=white" alt="Java 11" />
  <img src="https://img.shields.io/badge/Ontimize%20Boot-Spring%20Boot-6DB33F?logo=springboot&logoColor=white" alt="Ontimize Boot" />
  <img src="https://img.shields.io/badge/Angular-8-DD0031?logo=angular&logoColor=white" alt="Angular 8" />
  <img src="https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white" alt="TypeScript" />
  <img src="https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white" alt="PostgreSQL" />
  <img src="https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white" alt="Docker" />
</p>

<p align="center">
  <a href="https://subsify.netlify.app">Live demo</a> ·
  <a href="https://github.com/noagsa/Subsify/blob/main/Documentaci%C3%B3n/Memoria_Subsify.pdf">Project report (ES)</a> ·
  <a href="https://github.com/noagsa/Subsify/blob/main/Documentaci%C3%B3n/Presentaci%C3%B3n_Subsify.pdf">Slides (ES)</a>
</p>

<p align="center">
  <img src="docs/screenshots/home.png" alt="Subsify home screen" width="85%" />
</p>

---

## 📌 About the project

Most digital services today work on a subscription model: streaming, music, e-learning, software… Each one is cheap on its own, but together they add up, and it's easy to keep paying for services you barely use.

**Subsify** is a web app that centralises all of a user's subscriptions, reminds them of upcoming renewals and price changes, and shows a clear picture of their monthly spending so they can decide what to keep and what to cancel.

> Final project of the Higher Technician in Web Application Development (DAW) · CIFP A Carballeira · 2023.
> Developed during my internship at Imatia Innovation, using Scrum in four two-week sprints.

---

## ✨ Features

### 👤 Users

- **Renewal dashboard:** upcoming renewals with payment date, price and whether the price goes up or down.
- **Subscription list:** active subscriptions with monthly cost, next renewal, plan and category, plus the total spent this month.
- **Filters and charts:** filter by category and see a monthly chart of what each subscription costs.
- **Spending history:** total spending per month grouped by category, with a date filter.
- **Shared accounts:** split a subscription with registered users or with people who aren't on Subsify.
- **Promotions:** record temporary discounts, with or without an end date.
- **Custom platforms:** add services that aren't in the catalogue yet.
- **Cancellation reminders:** untick _Renew_ and Subsify reminds you to cancel, with a direct link to the platform.
- **Two languages:** English and Spanish.

### 🛠️ Administrators

- Manage platforms, categories and price plans.
- Keep a price history for each plan and schedule future price changes, which are then shown to users.
- Review the custom platforms created by users, filter them by number of users and add the most popular ones to the catalogue.

---

## 🖼️ Screenshots

| Subscriptions                                            | Spending history                                                 |
| -------------------------------------------------------- | ---------------------------------------------------------------- |
| ![Subscription list](docs/screenshots/subscriptions.png) | ![Spending history chart](docs/screenshots/spending-history.png) |

| Subscription detail                                              | Admin · Platforms                                             |
| ---------------------------------------------------------------- | ------------------------------------------------------------- |
| ![Subscription detail](docs/screenshots/subscription-detail.png) | ![Admin platforms list](docs/screenshots/admin-platforms.png) |

---

## 🧱 Tech stack

| Layer          | Technologies                                                                              |
| -------------- | ----------------------------------------------------------------------------------------- |
| **Backend**    | Java 11 · Spring · Ontimize Boot (REST API on Spring Boot) · Maven                        |
| **Frontend**   | Angular 8 · TypeScript · CSS · Ontimize Web (auth, roles and permissions, API components) |
| **Database**   | PostgreSQL · DBeaver                                                                      |
| **Deployment** | Docker · Render (backend and database) · Netlify (frontend)                               |
| **Tools**      | IntelliJ IDEA · VS Code · Postman · Git and GitHub · Draw.io                              |

---

## 🏗️ Architecture

```
Subsify/
├── backend/
│   ├── backend-api/     # Service interfaces (IService)
│   ├── backend-boot/    # Main class (ServerApplication) and configuration
│   ├── backend-model/   # DAOs, SQL queries (*.xml) and the scheduled renewal task
│   ├── backend-ws/      # REST controllers
│   └── Dockerfile
├── frontend/            # Angular + Ontimize Web app
└── Documentación/       # Project report and slides
```

Each database entity follows the same structure in the backend. Taking `Category` as an example:

- `CategoryController` exposes the REST endpoint.
- `ICategoryService` and `CategoryService` define and implement the CRUD operations.
- `CategoryDao` and `CategoryDao.xml` hold the column names and SQL queries.

A **scheduled task** (`ScheduledTask`) renews expired subscriptions and applies new prices when they come into effect.

### Data model

| Entity                              | Purpose                                                                                   |
| ----------------------------------- | ----------------------------------------------------------------------------------------- |
| `subscription`                      | A user's subscription, including whether it should auto-renew                             |
| `sub_lapse`                         | Each period between renewals, which keeps a spending history                              |
| `sub_lapse_custom`                  | Periods with a promotional price                                                          |
| `user_sub`                          | Links users and subscriptions, so accounts can be shared (also with unregistered people)  |
| `platform` · `category`             | The services available and their category                                                 |
| `plan` · `plan_price` · `frequency` | Price plans, their price history and their billing frequency (monthly, quarterly, yearly) |

Users, roles and permissions are managed with Ontimize's role-based security. Complex queries across several tables use PostgreSQL `WITH` clauses (CTEs) instead of nested subqueries to keep them readable.

---

## 🚀 Getting started

### Prerequisites

- [Java 11](https://adoptium.net/temurin/releases/?variant=openjdk11)
- [Maven](https://maven.apache.org)
- [NVM](https://github.com/coreybutler/nvm-windows) with Node.js 12.22.10, the version Ontimize Web requires
- A PostgreSQL database ([creation script](https://gist.github.com/NoaSalgado/b1147b511eaf967a9b762ecc65085743))

### Backend

```bash
git clone https://github.com/noagsa/Subsify.git
cd Subsify/backend
```

The database connection is read from environment variables, so no credentials are stored in the code:

```bash
export DATABASE_URL=jdbc:postgresql://<host>:<port>/<database>
export DATABASE_USER=<user>
export DATABASE_PASSWORD=<password>
```

Then install the dependencies and start the server:

```bash
mvn clean install
```

Run `ServerApplication` (`backend-boot/src/main/java/com/campusdual/ServerApplication.java`). The API starts at `http://localhost:33333`.

### Frontend

```bash
cd Subsify/frontend
nvm use 12.22.10
npm install
npm start
```

Open `http://localhost:4200`. The API address is set in `src/app/app.config.ts`.

---

## ☁️ Deployment

- **Database and backend on Render:** the backend runs in a Docker container (multi-stage `Dockerfile` with Maven and OpenJDK) and takes its database connection from environment variables.
- **Frontend on Netlify:** the production build (`npm run build`) is deployed from the `/dist` folder.

> The demo uses free plans, so the first load can take a while.

---

## 🧪 Testing

- Form validation with error messages for incorrect data.
- Tested on Chrome, Firefox, Opera and Edge.
- Lighthouse report: good accessibility score. Performance is the weak point, mainly because Ontimize Web loads many libraries the app doesn't need.

---

## 🔭 Roadmap

- [ ] Mobile version
- [ ] Better performance, including a full migration to plain Angular
- [ ] Saving tips, such as cheaper alternatives or overlapping services
- [ ] Usage tracking, to see how much each service is really used
- [ ] Reviews and communication between users
- [ ] Usage statistics for administrators (sign-ups, cancellations, most popular services)

---

## 👩‍💻 Author

**Noa González Salgado**

[![GitHub](https://img.shields.io/badge/GitHub-noagsa-181717?logo=github)](https://github.com/noagsa)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Noa%20González-0A66C2?logo=linkedin)](https://www.linkedin.com/in/noa-gonzalez)
