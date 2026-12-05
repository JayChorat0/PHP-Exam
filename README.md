# Real Estate Property Portal

A PHP + MySQL + Bootstrap 5 web application where registered users can list and manage real estate properties.

## Features

- User registration and login (`password_hash` / `password_verify`, PHP sessions)
- Dashboard with responsive Bootstrap property cards
- Add, edit and delete properties with image upload
- Manage properties table view
- User management (edit / delete users)
- Bootstrap UI components page
- Excel (.xlsx) and PDF download buttons
- Session-protected pages, CSRF protection, prepared statements

## Tech Stack

HTML, CSS, Bootstrap 5, PHP, MySQL

## Requirements

- PHP 7.4+ with `mysqli`, `mbstring`, `fileinfo` and `zip` extensions
- MySQL / MariaDB
- XAMPP, WAMP or Laragon

## Installation

1. Copy the project folder to your web root (e.g. `C:\xampp\htdocs\real-estate-portal`).
2. Start Apache and MySQL.
3. Import `database.sql` using phpMyAdmin.
4. Update the database credentials in `db.php` if needed.
5. Make sure the `uploads/` folder is writable.
6. Open `http://localhost/real-estate-portal/` in your browser.

## Project Structure

| File | Description |
|------|-------------|
| `db.php` | Database connection |
| `header.php` / `footer.php` | Common layout |
| `register.php` / `login.php` / `logout.php` | Authentication |
| `dashboard.php` | Property cards |
| `add_property.php` | Add property |
| `manage_properties.php` | Properties table |
| `edit_property.php` / `delete_property.php` | Update / delete property |
| `user_management.php` | Users table |
| `edit_user.php` / `delete_user.php` | Update / delete user |
| `ui_components.php` | Accordion and sample UI |
| `export_excel.php` / `export_pdf.php` | Downloads |
| `database.sql` | Database export |

## Database Tables

- `users` (id, full_name, email, password)
- `properties` (id, user_id, property_name, location, price, property_type, image, created_at)
