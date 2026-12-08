<p align="center">
  <img src="src/main/resources/static/logo.jpg" alt="Collexam Logo" width="120" style="border-radius: 20px;" />
</p>

<h1 align="center">Collexam</h1>

<p align="center">
  <strong>Portable College Comprehensive Exam &amp; Board Review Portal</strong><br />
  A lightweight, offline-ready Java &amp; SQLite web application built for multi-program exam preparation, analytics, and verified student contributions.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Java-17%2B-ED8B00?style=flat-square&logo=openjdk&logoColor=white" alt="Java 17+" />
  <img src="https://img.shields.io/badge/Database-SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white" alt="SQLite" />
  <img src="https://img.shields.io/badge/Frontend-HTML5%20%7C%20CSS3%20%7C%20JS-2563EB?style=flat-square" alt="Frontend" />
  <img src="https://img.shields.io/badge/Build-Maven-C71A36?style=flat-square&logo=apachemaven&logoColor=white" alt="Maven" />
</p>

---

## Overview

**Collexam** is a self-contained examination and review suite designed for college students preparing for comprehensive and licensure examinations. Powered by Java's built-in `HttpServer` and a single portable SQLite database file, it runs locally without requiring external database servers or complex web hosting setups.

---

## ✨ Key Features

- **🎓 Multi-Program Exam Coverage**  
  Supports 6 degree programs pre-seeded with **90 curated questions** (15 per program across Easy, Medium, and Hard tiers), complete with detailed answer explanations.
- **⏱️ Dual Exam Modes & Adaptive Timers**  
  - **Timed Simulation:** Per-item countdown timers (**Level 1 – 60s**, **Level 2 – 45s**, **Level 3 – 30s**) with full post-exam answer review.
  - **Practice & Study Mode:** Untimed sessions with immediate correctness feedback and explanations after every item.
- **🔐 Role-Based Access Control (RBAC)**  
  Secured with **SHA-256** password hashing and token-based sessions. Includes a one-time **Initial Admin Setup** on fresh databases, **Student Self-Registration**, and dedicated **Admin Account Management**.
- **✅ Question Submission & Approval Workflow**  
  Students can submit review questions that enter a **Pending Approvals** queue for Admin verification (`Approve & Publish` or `Reject`). Admins can also directly publish, edit, delete, and bulk-import questions via JSON.
- **📊 Performance Analytics & Trends**  
  Dashboard KPIs track total approved questions, pending approvals, exam attempts, average score, passing rate (**≥ 75%** threshold), and a 10-run score trend chart.
- **🏆 Program & Global Leaderboards**  
  Ranks top performers by best score, average score, and total attempts—filterable per degree program or across all courses.
- **🚀 Zero-Setup Portable Architecture**  
  Automatically initializes and seeds `data/collexam.db`, resolves port conflicts automatically (`8080–8090`), and opens the portal in the default browser on launch.

---

## 📚 Supported Degree Programs

| Code | Degree Program | Core Topics Covered |
| :--- | :--- | :--- |
| **BSIS** | BS in Information Systems | Database Systems, Systems Analysis, Enterprise Architecture, Networking, IT Governance |
| **BSENTREP** | BS in Entrepreneurship | Business Planning, Opportunity Seeking, Marketing, Operations, Venture Finance |
| **BSTM** | BS in Tourism Management | Tourism Planning, Hospitality Operations, Tour Guiding, Sustainable Tourism, Travel Law |
| **BSA** | BS in Accountancy | Financial Accounting, Auditing, Taxation, Cost Accounting, Regulatory Framework |
| **BSAIS** | BS in Accounting Information System | AIS Controls, ERP Systems, Internal Audit, IT Risk, Business Process Modeling |
| **CRIMINOLOGY** | BS in Criminology | Criminal Law, Law Enforcement Admin, Crime Detection, Forensic Science, Correctional Admin |

---

## 🛠️ Tech Stack

| Layer | Technology |
| :--- | :--- |
| **Backend** | Java 17+, `com.sun.net.httpserver.HttpServer`, JDBC |
| **Database** | SQLite (`sqlite-jdbc`) — single local file (`data/collexam.db`) |
| **JSON Serialization** | Google Gson |
| **Frontend** | HTML5, CSS3 (Responsive Split-Screen & Dashboard UI), Vanilla JavaScript (ES6+) |
| **Security** | SHA-256 Password Hashing, In-Memory Bearer/Header Session Tokens |
| **Build Tool / IDE** | Apache Maven / Apache NetBeans |

---

## 📂 Project Structure

```text
Collexam/
├── data/
│   └── collexam.db                      # Auto-generated portable SQLite database
├── src/
│   └── main/
│       ├── java/
│       │   └── com/
│       │       └── collexam/
│       │           └── CollexamApp.java # Embedded HTTP server, REST API, SQLite init & seeder
│       └── resources/
│           └── static/
│               ├── index.html           # Complete Single-Page UI (HTML + CSS + JS)
│               └── logo.jpg             # System logo & browser tab favicon
├── pom.xml                              # Maven dependencies (sqlite-jdbc, gson)
└── README.md
