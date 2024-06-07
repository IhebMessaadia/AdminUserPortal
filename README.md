# Admin & User Portal

A web portal for managing users, announcements and messages, built with **PHP**, **MySQL**, **HTML**, **CSS** and **JavaScript**. Built as the Internet-Based Programming (IBP) course project at Karabük University (2024).

<!-- Add a screenshot: put an image in a docs/ folder and uncomment the line below -->
<!-- ![Home page](docs/home.png) -->

## Features

- Admin login and registration
- User management: register, update and delete users
- Announcements and messages that admins post to users
- Responsive layout with a shared stylesheet

## Tech stack

| Layer | Technology |
|---|---|
| Frontend | HTML5, CSS3, JavaScript |
| Backend | PHP 8 |
| Database | MySQL / MariaDB |

## Getting started

### Prerequisites

- [XAMPP](https://www.apachefriends.org/) (or any Apache + PHP 8 + MySQL setup)

### Setup

1. Clone the repository into XAMPP's `htdocs` folder:
   ```bash
   git clone https://github.com/IhebMessaadia/AdminUserPortal.git
   ```
2. Start **Apache** and **MySQL** from the XAMPP control panel.
3. Open phpMyAdmin (`http://localhost/phpmyadmin`), create a database named `database` and import `src/database.sql`.
4. Visit `http://localhost/AdminUserPortal/src/home.html`.

## Project structure

```
src/
├── home.html           # Landing page
├── comlog.html         # Login
├── usereg.html         # User registration
├── userup.html         # User update
├── delete.html         # Delete user
├── announcement.html   # Announcements
├── message.html        # Messages
├── login.php / update.php / delete.php   # Server-side handlers
├── database.sql        # Database schema
├── styles.css
└── java.js
```

## Known limitations

This was a learning project. Before using it anywhere real, it would need prepared statements (to prevent SQL injection), hashed passwords and session-based authentication.

## Author

**Iheb Messaadia**: [GitHub](https://github.com/IhebMessaadia)
