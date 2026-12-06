# PeopleHub OS — Employee Management System

**PeopleHub OS** is a modern, web-based Employee Management System designed to replace scattered HR spreadsheets with a unified, interactive dashboard. Built with a responsive glassmorphism UI, it streamlines employee directory management, live shift attendance, leave approvals, peer recognition, and payroll calculations.

🌐 **Live Hosted Website:** [https://kosurichinmayee5-gif.github.io/EmployeeManagementSystem/](https://kosurichinmayee5-gif.github.io/EmployeeManagementSystem/)

---

## 🚀 Key Features

* **Role-Based Access Control (RBAC):** Supports dual login roles—**Administrator** (full management rights) and **Employee** (self-service access).
* **Smart Email-to-Name Authentication:** Automatically extracts and formats the user's display name from their corporate email ID upon sign-in, with one-click demo access.
* **Command Deck (Dashboard):** Features a live clock-in/clock-out shift timer, real-time headcount donut chart, department distribution bars, and a peer recognition (**Kudos**) feed.
* **Employee Directory (40 Records):** Pre-loaded with 40 structured employee profiles across 9 departments, complete with real-time search, department/status filters, CSV export, and full Add/Edit/Delete controls for Admins.
* **Shift Attendance Tracking:** Tracks daily check-in logs and allows presence verification across the team.
* **Leave Management Workflow:** Allows employees to apply for time off while granting Administrators exclusive authority to **Approve** or **Reject** pending requests.
* **Payroll & Compensation Ledger:** Automatically calculates total monthly payroll, average salary, and departmental budget allocation splits, allowing Admins to adjust individual salaries in real time.

---

## 🛠️ Technology Stack

* **Frontend Languages:** HTML5, CSS3 (Grid, Flexbox, Backdrop Filters), Vanilla JavaScript (ES6+)
* **Database / Storage:** HTML5 Browser `localStorage` with JSON serialization
* **Typography:** Google Fonts (`Plus Jakarta Sans`, `Space Grotesk`, `JetBrains Mono`)
* **Development & Hosting:** Visual Studio Code & GitHub Pages

---

## 📁 Repository Structure

```text
EmployeeManagementSystem/
├── docs/               # Software Engineering PBL Project Report (PDF / DOCX)
├── presentation/       # Project Presentation Slides (PPT / PPTX)
├── src/                # Source Code (index.html & core JavaScript snippets)
├── apis/               # Browser API & Storage Documentation
└── README.md           # Project Overview & Setup Guide
```

---

## 🔌 APIs & Data Persistence (`apis/`)

Because **PeopleHub OS** is a static front-end single-page application deployed on GitHub Pages, it does not rely on an external backend server. Instead, it utilizes built-in **Browser Web APIs**:

1. **Web Storage API (`localStorage`):**
   * Persists all 40 employee records, leave requests, kudos posts, and active user sessions locally inside the user's browser using `JSON.stringify()` and `JSON.parse()`.
2. **File & Blob API (`Blob` & `URL.createObjectURL`):**
   * Used in the `exportCSV()` module to dynamically generate and download the employee roster as a `.csv` file.
3. **Google Fonts API:**
   * Loads custom UI and monospace typography stylesheets.

### Planned Future Backend REST API Endpoints
For future scalability with a cloud database (such as PostgreSQL or MongoDB), the frontend render functions are structured to connect to the following REST endpoints:
* `GET /api/employees` — Fetch all employee records
* `POST /api/employees` — Onboard a new employee (Admin only)
* `PATCH /api/leaves/:id` — Approve or reject a leave request (Admin only)
* `PUT /api/payroll/:id` — Update employee compensation (Admin only)

---

## 💻 How to Run Locally

1. Clone or download this repository:
   ```bash
   git clone https://github.com/kosurichinmayee5-gif/EmployeeManagementSystem.git
   ```
2. Open the project folder in **Visual Studio Code**.
3. Open `index.html` in any modern web browser (Chrome, Edge, Firefox, or Safari)—no additional installation or server setup required.