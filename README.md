# 🥑 Guacamole – IT Helpdesk Ticketing System

A self‑hosted IT helpdesk ticketing system with login, ticket management, resolution tracking, confetti celebrations, and critical alerts.

Note: Not related to Apache Guacamole (remote desktop). The name is just for fun.

---

## Features

- 🔐 User authentication (session‑based)
- 🎫 Create, edit, view, delete, and resolve tickets
- ✍️ Resolution description when completing a ticket
- 🎉 Confetti animation on ticket resolution
- 🚨 Flashing critical alert for open tickets with Critical priority
- 📊 Dashboard with ticket statistics
- 🔍 Search & filter by status, priority, or keyword
- 📱 Responsive design

---

## Stack

| Frontend | Backend | Database | Server |
|----------|---------|----------|--------|
| HTML5, CSS3, JavaScript (vanilla) | PHP 7.4+ (PDO) | MySQL 5.7+ / MariaDB | Apache |

---

## Project Structure

guacamole/
├── index.html          # Main frontend (login + app)
├── api.php             # REST API (all backend logic)
├── LICENSE             # MIT license
└── README.md           # This file

---

## Installation

### 1. Prerequisites
- Apache with PHP ≥7.4
- MySQL ≥5.7
- (Recommended: XAMPP / WAMP / LAMP)

### 2. Place the project
Copy the guacamole folder into your Apache document root:
- XAMPP: C:\xampp\htdocs\guacamole\
- Linux: /var/www/html/guacamole/

### 3. Create the database
CREATE DATABASE helpdesk;

The api.php script will automatically create the tickets and users tables on first run.

### 4. Configure database credentials
Edit api.php and set:
$host = 'localhost';
$db   = 'helpdesk';
$user = 'root';          // your MySQL username
$pass = '';              // your MySQL password

### 5. Start Apache & MySQL
Start both services (XAMPP/WAMP control panel) and open http://localhost/guacamole/index.html.

---

## Default Login

| Username | Password |
|----------|----------|
| admin    | admin    |

⚠️ Change the password immediately via phpMyAdmin or by adding a new user.

---

## Usage

1. Log in with admin/admin.
2. The Dashboard shows stats and recent tickets.
3. Click New Ticket to create one.
4. Use All Tickets to search, filter, edit, delete, or complete tickets.
5. When you complete a ticket, add a resolution – confetti appears!
6. Any open ticket with Critical priority triggers a flashing red alert.

---

## API Endpoints

All endpoints are relative to api.php and require an active session.

| Endpoint | Method | Description |
|----------|--------|-------------|
| /login   | POST   | Authenticate |
| /logout  | POST   | Destroy session |
| /        | GET    | Fetch all tickets |
| /{id}    | GET    | Fetch one ticket |
| /        | POST   | Create ticket |
| /{id}    | PUT    | Update ticket |
| /{id}    | DELETE | Delete ticket |

Example login payload:
{ "username": "admin", "password": "admin" }

---

## Customization

- Change default password – edit the users table.
- Add more users – insert rows manually.
- Adjust status/priority lists – modify the ENUM definitions in api.php.
- Style changes – edit the <style> block in index.html.

---

## Troubleshooting

- Blank page – check browser console (F12) for errors.
- API returns HTML – ensure api.php has no stray characters before <?php.
- "Could not load tickets" – verify MySQL is running and the helpdesk database exists.
- Login fails – ensure the users table was created and the default admin exists.

---

## License

This project is licensed under the MIT License – see the LICENSE file for details.

Copyright (c) 2026 Heckerman-0

---

## Contributing

Pull requests and issues are welcome. For major changes, open an issue first.

Happy Ticketing! 🥑🎫
