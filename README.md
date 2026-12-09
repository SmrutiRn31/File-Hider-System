# File Hider System

A Java console application for managing hidden text files using MySQL and email-based OTP authentication.

## Features
- User registration and login with email OTP
- List stored files by user
- Hide text files in MySQL and restore them by ID
- Layered DAO, model, service and view packages

## Tech stack
Java 21, Maven, MySQL, JDBC, JavaMail.

## Setup
1. Install Java 21, Maven and MySQL.
2. Create a database with `users` (id, name, email) and `data` (id, name, path, email, bin_data) tables. Use auto-increment IDs and LONGTEXT for bin_data.
3. Set environment variables `DB_URL`, `DB_USER`, `DB_PASSWORD`, `SMTP_EMAIL` and `SMTP_PASSWORD` (Gmail app password).
4. Run `mvn compile exec:java -Dexec.mainClass=Main`.

Use disposable text files for testing: hiding deletes the original local file after database storage. File contents are stored as text, not encrypted. Keep backups and never commit credentials.
