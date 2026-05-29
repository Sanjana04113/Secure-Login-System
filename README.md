# Secure Login System

## Overview

Secure Login System is a cybersecurity-focused web application developed using Python Flask and SQLite. The project provides secure user registration and authentication with password hashing, SQL injection protection, and session management.

## Features

* User Registration
* Secure User Login
* Password Hashing using Bcrypt
* SQL Injection Protection using Parameterized Queries
* Session Management with Flask-Login
* Logout Functionality
* SQLite Database Integration
* Responsive and Simple User Interface
* Optional Two-Factor Authentication (2FA) Support

## Technologies Used

* Python
* Flask
* SQLite
* Flask-Bcrypt
* Flask-Login
* HTML
* CSS

## Security Features

### Password Hashing

Passwords are securely stored using Bcrypt hashing instead of plain text.

### SQL Injection Prevention

Parameterized SQL queries are used to protect against SQL injection attacks.

### Session Management

Authenticated sessions are managed using Flask-Login and include secure logout functionality.

## Project Structure

Secure_Login_System/

├── app.py

├── requirements.txt

├── README.md

├── static/

│   └── style.css

└── templates/

```
├── register.html

├── login.html

└── dashboard.html
```

## Installation

1. Clone the repository

```bash
git clone <repository-url>
```

2. Navigate to the project folder

```bash
cd Secure_Login_System
```

3. Install dependencies

```bash
pip install -r requirements.txt
```

4. Run the application

```bash
python app.py
```

5. Open your browser and visit

```text
http://127.0.0.1:5000
```

## Expected Outcome

The application provides a secure authentication system with encrypted passwords, secure session handling, and protection against common attacks such as SQL injection. This helps reduce unauthorized access and improves overall account security.

## Future Enhancements

* Two-Factor Authentication (2FA)
* Password Reset Functionality
* Email Verification
* Account Lockout After Multiple Failed Login Attempts
* Role-Based Access Control

## Author

Developed as part of a Cybersecurity Internship Project.
