# Installation Guide — MadrasaCMS Pro

This guide covers a standard local installation using XAMPP and a typical cPanel hosting setup.

> **Important:** The exact configuration-file location, database import filename, and setup flow depend on the contents of the release ZIP. Use the files included in your downloaded package as the source of truth. Do not guess configuration paths or rename application files.

## 1. Requirements

- PHP and Apache web server
- MySQL or MariaDB
- A modern web browser
- XAMPP for local Windows installation, or compatible PHP/MySQL hosting

The exact minimum PHP and database versions have not yet been documented for this release. Confirm compatibility with your hosting provider before deploying to production.

## 2. Local installation with XAMPP

1. Install XAMPP.
2. Start **Apache** and **MySQL** from the XAMPP Control Panel.
3. Download the latest project package from the [GitHub Releases page](https://github.com/iqbal7265/MadrasaCMS-Pro/releases). If no formal release is available, use the ZIP identified by the project maintainer.
4. Extract the package into your XAMPP `htdocs` folder.
5. Open phpMyAdmin (usually `http://localhost/phpmyadmin`).
6. Create a new, empty database for this installation.
7. Import the SQL database file supplied with the release package, if one is included.
8. Locate the database configuration file in the extracted project and enter the database name, username, password, and host for your local environment. Do not upload or share real credentials.
9. Open the project folder through your browser, for example: `http://localhost/MadrasaCMS-Pro/`. Use the actual extracted folder name if it is different.
10. Follow any first-run instructions supplied with the package.

## 3. cPanel hosting

1. Back up the target website directory and database before making changes.
2. In cPanel, create a MySQL database and a database user. Grant the required privileges to that user.
3. Upload the release ZIP to the intended website directory and extract it.
4. Import the SQL file supplied with the release package through phpMyAdmin, if one is included.
5. Update the application's database configuration with the database host, database name, username, and password provided by your hosting environment.
6. Confirm that the hosting account uses a PHP version compatible with the application.
7. Visit the website URL and follow any package-specific setup instructions.

## 4. Security checklist

- Never commit production database credentials, passwords, API keys, or private configuration files.
- Change any default login credentials before using the system.
- Use HTTPS on a public website.
- Keep PHP, MySQL/MariaDB, and the hosting environment updated.
- Restrict access to installation, backup, and configuration files where appropriate.
- Take regular, tested backups of both application files and the database.
- Do not use real student or staff data in a public demo or issue report.

## 5. Troubleshooting

### Database connection error
Check the database host, name, username, password, and user privileges. Confirm that MySQL/MariaDB is running.

### Blank page or PHP error
Check the PHP error log and confirm that the hosting PHP version and required extensions are compatible with the application.

### Page not found or 404
Confirm that the project files are in the correct web directory and that the URL matches the extracted folder. Check the web server rewrite configuration only if the application requires it.

### Import error
Confirm that you selected the SQL file supplied with the same release package and that the target database is empty or intentionally prepared for the import.

## 6. Need help?

For a reproducible bug report, include:
- The release/package version
- PHP and MySQL/MariaDB versions
- The steps that caused the issue
- The exact error message (remove passwords, personal data, and other secrets)

Open an issue in the [GitHub repository](https://github.com/iqbal7265/MadrasaCMS-Pro/issues).

---

Return to the [project README](README.md).
