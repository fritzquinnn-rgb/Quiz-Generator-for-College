# Collexam 1.0 🎓
> **Present Name:** Collexam 1.0  
> **Former Name:** CollegeGeneratorQuiz (*Quiz Generator for College*)

**Collexam 1.0** is an upgraded, web-based academic quiz and board exam preparation system designed for college students. Originally built as a desktop Java Swing application (**CollegeGeneratorQuiz**), version **1.0** transforms the platform into a modern full-stack web application powered by a lightweight Java REST backend, an embedded **SQLite** relational database, and a responsive **HTML5/CSS3/JavaScript** interface.

---

## 🚀 What's New in Collexam 1.0 (Upgrade from CollegeGeneratorQuiz)
* **Modern Web Interface:** Migrated from Java Swing desktop panels to a responsive HTML5/CSS3/JS frontend with **Dark/Light Mode**, circular score rings, animated progress bars, and keyboard shortcuts (`A–D` to answer, `Enter` for next).
* **SQLite Relational Database:** Replaced flat CSV files with a self-contained SQLite database (`data/collexam.db`) via JDBC that automatically initializes its schema and seeds 90 built-in questions on first launch.
* **Dual Exam Modes:**
  * **Guided Review Mode:** Instant answer validation and detailed explanations after every item.
  * **Board Simulation Mode:** Timed exam simulation with deferred feedback until final submission.
* **Analytics & Question Bank Manager:** Includes topic-by-topic performance breakdowns, score history with CSV export, and a built-in UI to add or delete custom questions.

---

## 📚 Covered Degree Programs & Levels
Collexam 1.0 includes **90 built-in questions** (15 per program) categorized into three difficulty tiers:
* **BSIS** — BS in Information Systems
* **BSEntrep** — BS in Entrepreneurship
* **BSTM** — BS in Tourism Management
* **BSA** — BS in Accountancy
* **BSAIS** — BS in Accounting Information System
* **Criminology** — BS in Criminology

| Difficulty Level | Focus | Time Limit |
| :--- | :--- | :--- |
| **Level 1 — Easy** | Core Foundations & Concepts | 60 seconds / item |
| **Level 2 — Medium** | Practical Application & Analysis | 45 seconds / item |
| **Level 3 — Hard** | Mastery & Licensure / Board Prep | 30 seconds / item |

---

## 🛠️ Tech Stack
* **Backend:** Java 17+, Built-in `com.sun.net.httpserver.HttpServer` REST API, Maven
* **Database:** SQLite (`org.xerial:sqlite-jdbc`)
* **JSON Serialization:** Google Gson (`com.google.code.gson:gson`)
* **Frontend:** HTML5, CSS3 (Custom Properties / Responsive Grid), Vanilla JavaScript (Fetch API)

---

## ▶️ How to Run Locally

### Prerequisites
* **Java Development Kit (JDK) 17 or 21**
* **Apache Maven** (or any Java IDE such as NetBeans, IntelliJ IDEA, or VS Code)

### Steps via Command Prompt / Terminal
1. Clone the repository:
   ```bash
   git clone https://github.com/<your-username>/Collexam.git
   cd Collexam
   ```
2. Compile and start the server:
   ```bash
   mvn clean compile
   mvn exec:java
   ```
3. Open your browser and visit **`http://localhost:8080`** (launches automatically on supported desktops). The SQLite database (`data/collexam.db`) will be generated automatically on first run.

---

## 📁 Project Structure
```text
Collexam/
├── pom.xml
└── src/
    └── main/
        ├── java/com/collexam/
        │   ├── Main.java
        │   ├── db/          # SQLite connection & 90-question seeder
        │   ├── model/       # Program, Level, Question, ScoreRecord
        │   ├── repository/  # JDBC CRUD operations
        │   └── web/         # REST API & static file HTTP server
        └── resources/
            ├── db/schema.sql
            └── static/      # index.html, styles.css, app.js
```
