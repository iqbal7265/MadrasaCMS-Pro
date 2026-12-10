# MadrasaCMS Pro

**An open-source Madrasa Management System built with PHP and MySQL.**

MadrasaCMS Pro is intended to help madrasa administrators manage day-to-day academic and administrative work through a web-based system.

## Project Information

- **Project:** MadrasaCMS Pro
- **Current release:** v1.0.0
- **Technology:** PHP, MySQL
- **License:** MIT
- **Supported environments:** Windows 10 with XAMPP and compatible cPanel hosting

## Features

The project includes madrasa administration workflows such as student records and finance/fee payment management. Available modules and behavior may vary by the included release package.

## Requirements

- PHP-enabled web server (for example, Apache)
- MySQL or MariaDB database
- A modern web browser
- XAMPP for local Windows installation, or compatible PHP/MySQL hosting for deployment

> Check the release package and hosting provider documentation for the exact PHP and MySQL/MariaDB versions supported by your copy.

## Installation

### Local installation (Windows 10 + XAMPP)

1. Install and start Apache and MySQL from XAMPP.
2. Extract the MadrasaCMS Pro release ZIP into your XAMPP `htdocs` directory.
3. Create a new MySQL database using phpMyAdmin.
4. Import the SQL database file included in the release package.
5. Update the application's database connection settings with your local database name, username, and password.
6. Open the project URL in your browser, for example `http://localhost/MadrasaCMS-Pro/`.

### cPanel hosting

1. Create a MySQL database and database user in cPanel.
2. Upload and extract the release ZIP into the intended website directory.
3. Import the SQL file included in the release package using phpMyAdmin.
4. Update the application's database connection settings with the cPanel database name, username, and password.
5. Open the website URL and complete any setup steps provided by the release package.

**Important:** File and database names can differ depending on the extracted package and hosting setup. Follow any package-specific installation notes. Never publish real database credentials, API keys, or passwords.

## Download

Visit the repository's **Releases** page to download the available release package:

https://github.com/iqbal7265/MadrasaCMS-Pro/releases

## Security

- Do not commit passwords, API keys, private configuration files, or production database credentials.
- Use unique, strong credentials for every installation.
- Keep PHP, MySQL/MariaDB, and the hosting environment updated.
- Back up the database and application files before making upgrades.

## License

This project is distributed under the [MIT License](LICENSE).

## Contributions

Bug reports and improvement suggestions are welcome. Please open an issue in this repository with clear steps to reproduce a problem. Do not include private user data, passwords, or production credentials in issues.

---

**Repository:** https://github.com/iqbal7265/MadrasaCMS-Pro
