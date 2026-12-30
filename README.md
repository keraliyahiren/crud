# PHP CRUD Application

A PHP and MySQL application demonstrating common database operations: creating, reading, updating, deleting, searching, and paginating records.

## Features

- Insert new records
- Display records in a listing
- Update existing records
- Delete records
- Search records
- Paginate listing results
- Check username availability

## Technology stack

- PHP
- MySQL
- HTML, CSS, and JavaScript
- MySQLi

## Repository layout

```text
crud/
├── add.php
├── check_username.php
├── dbconnect.php
├── delete.php
├── insert.php
├── listing.php
├── pagination.php
├── search.php
├── update.php
├── update_data.php
├── style.css
├── js/
├── photos/
└── README.md
```

## Local setup

1. Install XAMPP (or another Apache, PHP, and MySQL environment).
2. Clone or download this repository into the web server document root, such as `C:\xampp\htdocs\crud`.
3. Start Apache and MySQL.
4. Create a MySQL database named `crudtest` or update the database name in `dbconnect.php`.
5. Import the required table schema and data. The schema must match the columns referenced by the PHP scripts.
6. Open the project at `http://localhost/crud/`.

## Database configuration

The current `dbconnect.php` uses local development defaults:

- Host: `localhost`
- User: `root`
- Database: `crudtest`

It currently contains a blank password. These defaults are only suitable for a local development environment. Do not use them in production. Do not commit real passwords or other credentials.

## Security checklist

Before using this application beyond a local learning environment:

- Use prepared statements for every query containing user input.
- Validate input on the server.
- Escape output before rendering it in HTML.
- Add CSRF protection to state-changing forms.
- Require authentication and authorization where appropriate.
- Store database credentials outside the public web root.
- Hash passwords with PHP's password hashing APIs if accounts are added.

## Author

**Hiren Keraliya**  
[GitHub](https://github.com/keraliyahiren) · [LinkedIn](https://linkedin.com/in/keraliyahiren/)
