# 🥛 FRIDA — Milk Society Management System

FRIDA is a web-based application developed to manage the daily activities of a milk society. It provides separate modules for **Admin, Manager, User, and Guest**, supporting member management, milk collection records, product stock, notifications, and communication.

---

## ✨ Key Modules

| Module | Main responsibilities |
|---|---|
| 🛡️ **Admin** | Manage users and managers, approve registrations, manage products and stock, set milk rates, publish notifications, and respond to complaints and feedback. |
| 👨‍💼 **Manager** | Record members' daily milk collections and update product stock received by the society. |
| 👤 **User** | Register, manage profile details, view milk collection records and bills, and submit complaints and feedback. |
| 👋 **Guest** | Access the registration and login process. |

## 🔄 System Overview

```mermaid
flowchart TD
    G[👋 Guest] --> R[Registration / Login]
    R --> A[🛡️ Admin Approval]
    A --> U[👤 User Module]
    A --> M[👨‍💼 Manager Module]
    A --> AD[🛡️ Admin Module]

    M --> C[Milk Collection Records]
    M --> S[Product Stock Updates]
    U --> V[View Collection Details and Bills]
    U --> F[Complaints and Feedback]
    AD --> N[Notifications]
    AD --> F
    C --> DB[(🗄️ MySQL Database)]
    S --> DB
    V --> DB
    N --> DB
    F --> DB
```

## 🧩 Technology Stack

| Technology | Purpose |
|---|---|
| 🐘 PHP | Server-side development |
| 🌐 HTML | Web page structure |
| 🎨 CSS | Page styling |
| ⚡ JavaScript | Client-side scripting |
| 🐬 MySQL | Database |
| 🧰 WAMP / Apache | Local development server |
| 🦊 Mozilla Firefox | Browser listed in the project report |

## 🏗️ Application Architecture

```mermaid
flowchart TB
    B[🦊 Web Browser]
    subgraph Application
        UI[🌐 HTML / CSS / JavaScript]
        PHP[🐘 PHP Application]
    end
    DB[(🐬 MySQL Database)]

    B <--> UI
    UI <--> PHP
    PHP <--> DB
```

## 🗃️ Database

The project report describes database tables covering the following areas:

- `tbl_admin` — administrator details
- `tbl_district`, `tbl_place` — district and place details
- `tbl_society` — society and manager details
- `tbl_user` — user details
- `tbl_collection` — milk collection records
- `tbl_product`, `tbl_productstock` — product and stock details
- `tbl_productsales` — product sales
- `tbl_ratesetting` — milk rate settings
- `tbl_Notification` — notifications
- `tbl_complaint`, `tbl_feedback` — complaints and feedback

## ⚙️ Local Setup

The project report specifies a PHP and MySQL environment using WAMP.

1. Install **WAMP Server**.
2. Copy the project folder into the WAMP `www` directory.
3. Start the Apache and MySQL services.
4. Create the project database in phpMyAdmin.
5. Import the database SQL file, if it is included in the repository.
6. Configure the database connection in the project’s PHP files.
7. Open the application in a browser using:

   `http://localhost/<project-folder>/`

> **Note:** The report does not specify the database name or the exact database connection file. Check the project source files for these details.

## 🚀 Future Enhancements

The project report suggests the following possible improvements:

- 📱 Mobile application
- 📊 Advanced analytics and insights
- 📡 IoT integration for milk collection
- 💳 Online payment integration
- 🌍 Multi-language support
- 🤖 Machine learning features
- 🔐 Further security enhancements
- 💾 Data backup and recovery

---

<p align="center">
  <strong>FRIDA — Milk Society Management System</strong><br>
  <sub>Project documentation and implementation based on the accompanying project report.</sub>
</p>
