<h1 align="center">🏥 Tech Nexus CMS</h1>
<p align="center"><b>A full-stack Clinic Management System (SaaS) for medical practices</b></p>

<p align="center">
  <img src="https://img.shields.io/badge/React-20232A?style=flat-square&logo=react&logoColor=61DAFB" alt="React"/>
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript"/>
  <img src="https://img.shields.io/badge/Vite-646CFF?style=flat-square&logo=vite&logoColor=white" alt="Vite"/>
  <img src="https://img.shields.io/badge/Tailwind_CSS-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white" alt="Tailwind"/>
  <img src="https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white" alt="Node.js"/>
  <img src="https://img.shields.io/badge/Express-000000?style=flat-square&logo=express&logoColor=white" alt="Express"/>
  <img src="https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white" alt="SQLite"/>
  <img src="https://img.shields.io/badge/JWT-000000?style=flat-square&logo=jsonwebtokens&logoColor=white" alt="JWT"/>
</p>

> 🔒 **The source code is private.** This repository is a public showcase of the product.
> Recruiters and hiring managers can request a code walkthrough or temporary read access at **umarnasrullah870@gmail.com**.

![Dashboard](screenshots/02-dashboard.png)

---

## ✨ Features

- **Dashboard analytics:** today's appointments, active doctors, total patients, pending revenue, with charts
- **Patients & doctors:** full CRUD with detailed profiles and history
- **Appointments:** schedule, reschedule and track status (Scheduled / Completed / Cancelled)
- **Treatments & prescriptions:** record treatments and issue prescriptions
- **Billing & invoicing:** generate invoices, calculate tax and totals, track payments
- **Pharmacy inventory:** seeded medicine database with fast live search
- **Role-based access control:** Admin, Manager, Doctor and Staff roles with protected routes
- **Clinic settings:** clinic profile, logo upload, light / dark theme

## 🛡️ Security & architecture

- JWT authentication with an auto-attaching fetch wrapper that handles expired sessions
- Passwords hashed with bcrypt
- Route guards check both authentication and role before rendering
- Layered backend: routes → controllers → services → models (Express + SQLite)
- React Context for auth state, React Router for navigation

## 📸 Screenshots

| Login | Dashboard (dark mode) |
|---|---|
| ![Login](screenshots/01-login.png) | ![Dark mode](screenshots/03-dashboard-dark.png) |
| **Patients** | **Doctors** |
| ![Patients](screenshots/04-patients.png) | ![Doctors](screenshots/05-doctors.png) |
| **Appointments** | **Billing & invoices** |
| ![Appointments](screenshots/06-appointments.png) | ![Billing](screenshots/07-billing.png) |
| **Pharmacy inventory** | **Access control** |
| ![Pharmacy](screenshots/08-pharmacy-inventory.png) | ![Access control](screenshots/09-access-control.png) |
| **Settings / appearance** | |
| ![Settings](screenshots/10-settings-appearance.png) | |

## 🛠️ Tech stack

| Layer | Technologies |
|---|---|
| Frontend | React 18, TypeScript, Vite, Tailwind CSS, React Router, Lucide icons |
| Backend | Node.js, Express, TypeScript |
| Database | SQLite |
| Auth & security | JWT, bcryptjs, role-based access control |

## 👤 Author

**M. Umar Nasrullah**, Team Lead & Full-Stack Developer at Tech Nexus
[GitHub](https://github.com/umarnasrullah) · [LinkedIn](https://www.linkedin.com/in/muhammad-umar-nasrullah-657418264) · umarnasrullah870@gmail.com

---

© 2026 M. Umar Nasrullah. All rights reserved. The screenshots and descriptions in this repository may not be copied, reused or redistributed without written permission.
