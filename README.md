# EduCore — Tri-Portal Student Management System

**Role-based academic portal prototype with Student, Faculty/Staff, and Admin consoles, 1-click instant demo previews, fee payment QR workflow, and audit logging — paired with a Java Swing & SQL schema implementation in `src/`.**

[![Live Demo](https://img.shields.io/badge/Live%20Demo-GitHub%20Pages-2563eb?style=flat-square)](https://yashverma1611.github.io/student-management-system/)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg?style=flat-square)](LICENSE)

---

## Architecture & Author Role

- **Author & Engineer:** Yash Kumar Verma (Sole Builder)
- **Live Browser Demo (`index.html`):** Interactive Frontend Prototype built with HTML5, Tailwind CSS, and JavaScript (ES6+) — includes **1-Click Try as Student / Faculty / Admin** buttons so evaluators can inspect every portal without a login wall.
- **Java Desktop App (`src/`, `schema.sql`, `pom.xml`):** Java Swing + SQLite/JDBC desktop application included for local Maven execution.

## Running Locally

```bash
# Browser Prototype: open index.html in any modern browser
# Optional Java Desktop App:
mvn compile exec:java -Dexec.mainClass="com.sms.Main"
```

---

**Author:** Yash Kumar Verma · [Portfolio](https://yashverma1611.github.io/) · [GitHub](https://github.com/yashverma1611)
