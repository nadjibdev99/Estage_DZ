# 🎓 E-stage DZ

**Your Bridge to Professional Life in Algeria.**

E-stage DZ is a web platform that connects Algerian students looking for internships with companies offering them. It centralizes internship offers in one place, with filters built specifically for internships (not permanent jobs), and gives companies a dedicated tool to find and manage student candidates.

> 2nd Year Multidisciplinary Project (2CP), ESTIN: École Supérieure en Sciences et Technologies de l'Informatique et du Numérique, Academic Year 2025/2026.

---

## 📌 Table of Contents

- [Problem Statement](#-problem-statement)
- [Features](#-features)
- [Tech Stack](#-tech-stack)
- [Architecture](#-architecture)
- [Data Model](#-data-model)
- [Match Score](#-match-score)
- [API Overview](#-api-overview)
- [Security](#-security)
- [Project Structure](#-project-structure)
- [Getting Started](#-getting-started)
- [Screenshots](#-screenshots)
- [Team](#-team)
- [Roadmap](#-roadmap)

---

## 🎯 Problem Statement

In Algeria, internship offers are scattered across social media groups and generalist job sites (built mainly for permanent or fixed-term jobs) that lack internship-specific filters. Students waste time searching, and companies struggle to find and filter student profiles for short-term needs or end-of-study projects.

**E-stage DZ** answers this with a centralized, ergonomic and secure platform dedicated to the "student ↔ internship" relationship.

---

## ✨ Features

### 👤 Visitor
- Browse and filter the public list of internship offers
- Register / log in

### 🎓 Student
- Manage profile (university, major, graduation year, skills, bio, portfolio)
- Upload a CV (PDF)
- Search offers with advanced filters
- Apply in one click and get an automatic **Match Score**
- Track application status (Pending / Accepted / Rejected)
- "Profile Strength" indicator to encourage a complete profile
- Open support tickets

### 🏢 Company
- Company profile with legal verification (NIF, Registre de Commerce)
- Publish, edit and close internship offers
- Receive and review applications, view CVs
- Change candidate status (Accepted / Rejected)
- Dashboard with KPIs and recent applicants

### 🛡️ Administrator
- Global platform statistics
- Company validation (verified badge after checking legal documents)
- User management
- Support ticket management and resolution

### 🎨 UX / UI
- Dark mode (persisted in the browser)
- Responsive design (sidebar turns into a hamburger menu on mobile)
- Toast notifications, loading spinners and skeleton loaders
- Smooth animations with Framer Motion

---

## 🛠️ Tech Stack

| Layer | Technologies |
|-------|--------------|
| **Front-end** | React.js, Vite, Tailwind CSS, Framer Motion, React Router, Axios |
| **Back-end** | Node.js, Express.js |
| **Database** | MySQL (relational, SQL queries) |
| **Authentication** | JSON Web Tokens (JWT) + Role-Based Access Control (RBAC) |
| **File upload** | Multer |
| **Tools** | Git & GitHub, VS Code, Postman, Figma, Discord |

---

## 🏗️ Architecture

E-stage DZ uses a **Client–Server** architecture: a React Single Page Application (SPA) communicates with a REST API built with Express, which reads and writes to a SQL database.

```
┌──────────────┐   HTTP / JSON    ┌──────────────┐    SQL    ┌──────────────┐
│  React (SPA) │ ───────────────► │ Express API  │ ────────► │    MySQL     │
│  Vite :5173  │ ◄─────────────── │    :5000     │ ◄──────── │              │
└──────────────┘   JWT in header  └──────────────┘           └──────────────┘
```

**Front-end highlights**
- `ProtectedRoute` component restricts dashboards by role (`student`, `company`, `admin`) and redirects unauthorized users to their own dashboard.
- Global state managed with the React Context API (`AuthProvider`, `StudentProvider`, `CompanyDataProvider`, ...).
- Axios interceptor automatically redirects to the login page when the JWT is expired or invalid (401/403).

---

## 🗄️ Data Model

The main entities are:

- **User**: `id`, `role`, `email`, `password` (hashed), `status`, `avatar`, `createdAt`
- **Student** (inherits User): `firstName`, `lastName`, `university`, `major`, `graduationYear`, `resumeUrl`, `portfolioUrl`
- **Company** (inherits User): `companyName`, `industry`, `nif`, `registreCommerce`, `verificationStatus`
- **Job**: `id`, `role`, `location`, `duration`, `description`, `status`, `deadline`
- **Application**: `id`, `status`, `dateApplied`, `matchScore`
- **Ticket**: `id`, `type`, `status`, `subject`, `description`

**Relationships**
- `Company 1 ── * Job`: a company publishes many offers
- `Student * ── * Job` through `Application`: a student can apply to many offers, an offer receives many applications
- `User 1 ── * Ticket`: a user can open many support tickets

---

## 🎯 Match Score

At each application, the backend computes a compatibility score (0–100%) between the student profile and the job requirements. Recruiters can sort candidates by relevance, and students can estimate their chances.

| Criterion | Description | Weight |
|-----------|-------------|:------:|
| **Skills** | Overlap between student skills and required skills | 40% |
| **Field of study** | Student's major matches the offer's field | 25% |
| **Location** | Student and company are in the same wilaya | 20% |
| **Profile completeness** | CV (+5), bio (+4), profile picture (+3), phone (+3) | 15% |

```js
// Example: offer requires 3 skills, student has 2 of them
// skillScore = (2 / 3) * 40 ≈ 26.67
```

The final score is rounded and capped at 100.

---

## 🔌 API Overview

Base URL: `http://localhost:5000/api`

| Resource | Method | Endpoint | Description | Access |
|----------|:------:|----------|-------------|:------:|
| **Auth** | POST | `/auth/register` | Register a student or company | Public |
| | POST | `/auth/login` | Log in and receive a JWT | Public |
| | GET | `/auth/me` | Get the current user's profile | Auth |
| **Jobs** | GET | `/jobs` | List active offers (filters + pagination) | Public |
| | GET | `/jobs/:id` | Offer details | Public |
| | POST | `/jobs` | Publish an offer | Company |
| | PUT | `/jobs/:id` | Edit an offer | Company |
| | DELETE | `/jobs/:id` | Delete / close an offer | Company |
| **Applications** | POST | `/applications` | Apply to an offer | Student |
| | GET | `/applications/my` | My applications | Student |
| | GET | `/applications/job/:jobId` | Applicants for an offer | Company |
| | PUT | `/applications/:id/status` | Accept / reject an application | Company |
| **Profile** | PUT | `/profile/student` | Update student profile | Student |
| | PUT | `/profile/company` | Update company profile | Company |
| | POST | `/profile/upload-cv` | Upload a CV (PDF) | Student |
| | POST | `/profile/upload-logo` | Upload company logo | Company |
| **Admin** | GET | `/admin/stats` | Global statistics | Admin |
| | GET | `/admin/users` | List all users | Admin |
| | PUT | `/admin/verify/:id` | Verify a company | Admin |
| | GET | `/admin/tickets` | List support tickets | Admin |
| | PUT | `/admin/tickets/:id` | Resolve a ticket | Admin |

---

## 🔐 Security

- **JWT authentication**: every protected route goes through `authMiddleware`, which verifies the token from the `Authorization: Bearer <token>` header.
- **RBAC**: `authorizeRole(...roles)` middleware restricts routes by role (e.g. only `company` can publish offers, only `admin` can verify companies).
- **Protected front-end routes**: users cannot reach another role's dashboard by typing the URL.
- **Secure file upload (Multer)**:
  - MIME type filtering (CV → PDF only, logo → JPEG/PNG/WebP)
  - 5 MB maximum file size
  - Unique file names (`<userId>_<timestamp>.<ext>`)
  - Files stored by type in `uploads/cvs`, `uploads/logos`, `uploads/documents`
- **Hashed passwords** and secrets stored in environment variables.
- **CORS** configured to allow only the front-end origin.

---

## 📁 Project Structure

```
e-stage-dz/
├── client/                  # React front-end (Vite)
│   ├── src/
│   │   ├── App.jsx          # Routing + ProtectedRoute
│   │   ├── context/         # AuthContext, ThemeContext, ...
│   │   ├── components/
│   │   └── pages/           # Landing, Student, Company, Admin
│   └── ...
└── server/                  # Express back-end
    ├── server.js            # Entry point
    ├── routes/              # authRoutes, jobRoutes, applicationRoutes, ...
    ├── middleware/          # authMiddleware, role authorization, upload config
    ├── uploads/             # cvs/, logos/, documents/
    └── ...
```

> ⚠️ Adjust the folder names above to match your actual repository layout.

---

## 🚀 Getting Started

### Prerequisites

- [Node.js](https://nodejs.org/) (LTS version)
- [MySQL](https://www.mysql.com/)
- npm

### 1. Clone the repository

```bash
git clone https://github.com/<your-username>/<your-repo>.git
cd <your-repo>
```

### 2. Set up the database

Create a MySQL database and import the SQL schema:

```bash
mysql -u <user> -p -e "CREATE DATABASE estage_dz;"
mysql -u <user> -p estage_dz < database/schema.sql
```

### 3. Configure and run the back-end

```bash
cd server
npm install
```

Create a `.env` file in `server/`:

```env
PORT=5000
DB_HOST=localhost
DB_USER=your_db_user
DB_PASSWORD=your_db_password
DB_NAME=estage_dz
JWT_SECRET=your_super_secret_key
```

Start the server:

```bash
npm run dev
```

### 4. Run the front-end

```bash
cd client
npm install
npm run dev
```

The app is now available at **http://localhost:5173** and the API at **http://localhost:5000**.

---

## 📸 Screenshots

> Add your screenshots to a `docs/` or `screenshots/` folder and reference them here.

| Landing page | Student dashboard |
|:---:|:---:|
| ![Landing](docs/landing.png) | ![Student](docs/student-dashboard.png) |

| Company dashboard | Admin panel |
|:---:|:---:|
| ![Company](docs/company-dashboard.png) | ![Admin](docs/admin-panel.png) |

---

## 👥 Team

| Member | Role |
|--------|------|
| **Nadjib Kennouche** | Team leader, Front-end & Back-end developer |
| **Lariba Louai** | Database designer & report writer |
| **Mersis Azzedine** | Back-end developer (REST API, business logic, security middlewares) |

**Supervised by:** Mme. Boukhama
**School:** ESTIN, Département MI

---

## 🗺️ Roadmap

- [ ] **AI-based matching**: replace the rule-based scoring with a Machine Learning model
- [ ] **Real-time messaging**: live chat between students and recruiters using WebSockets

---

## 📄 License

This project was developed for academic purposes. Add a license here if you plan to open-source it (e.g. MIT).
