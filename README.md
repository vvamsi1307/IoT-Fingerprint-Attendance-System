# IoT Fingerprint Attendance System

A contactless attendance platform. **ESP32 fingerprint terminals** post scans to a **PHP/MySQL web dashboard**, which records time-in and time-out and manages users and devices. It was used by **100+ users** and presented at **ICGCP 2025** (Sapthagiri College of Engineering, Bengaluru).

![ESP32](https://img.shields.io/badge/ESP32-IoT-E7352C?style=for-the-badge&logo=espressif&logoColor=white) ![PHP](https://img.shields.io/badge/PHP-777BB4?style=for-the-badge&logo=php&logoColor=white) ![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white) ![Bootstrap](https://img.shields.io/badge/Bootstrap-7952B3?style=for-the-badge&logo=bootstrap&logoColor=white)

## Architecture

```mermaid
flowchart LR
  S[Fingerprint sensor] --> E[ESP32 terminal]
  E -->|HTTP GET getdata.php<br/>device_token + fingerprint_id| API[PHP endpoint]
  API --> DB[(MySQL<br/>users · users_logs · devices)]
  DB --> UI[Admin dashboard]
  UI --> X[Excel export]
```

## Features
- **Device-authenticated check-in/out.** Each terminal has a `device_uid` token. The first scan of the day logs time-in and the second logs time-out.
- **Enrolment mode.** Devices can be switched between attendance and enrolment from the dashboard.
- **User management.** Add, update and remove users and link them to fingerprint IDs and departments.
- **Attendance logs** with date filters, plus **Export to Excel**.
- **Admin auth** with login and password reset. Queries use **prepared statements** (`mysqli_stmt`).

## Database

| Table | Holds |
|---|---|
| `users` | name, serial number, `fingerprint_id`, department, `device_uid` |
| `users_logs` | check-in date, time-in, time-out per fingerprint |
| `devices` | registered terminals, department, mode |
| `admin`, `pwd_reset` | dashboard accounts and reset tokens |

## Setup (XAMPP)
1. Copy the repo to `htdocs/` and start Apache and MySQL.
2. In phpMyAdmin, import `biometricattendace.sql`.
3. Set DB credentials in `connectDB.php`.
4. Register a device in **Devices**, then put its token in the ESP32 firmware.

---

<sub>Designed and built by <b>Veerapalli Vamsi</b> · Embedded Systems &amp; PCB Design · <a href="https://www.linkedin.com/in/veerapallivamsi">LinkedIn</a> · <a href="https://github.com/vvamsi1307">GitHub</a> · <a href="mailto:v.vamsi1307@gmail.com">Email</a></sub>
