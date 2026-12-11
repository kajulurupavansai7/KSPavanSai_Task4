# Login Authentication System

## Overview
A simple authentication system that allows users to register, log in, and access a protected dashboard. It includes password validation, duplicate user checking, credential verification, and logout functionality.

## Features
- User registration with username/email and password.
- Password validation requiring at least 8 characters and one number.
- Duplicate username/email detection.
- Login with registered credentials.
- Error handling for incorrect credentials.
- Protected dashboard accessible only after successful login.
- Automatic redirection to the login page when no valid session exists.
- Logout functionality.
- Password hashing using a basic hashing approach.
- Form validation to prevent empty submissions.

## Technologies Used
- HTML5
- CSS3
- JavaScript (Vanilla)
- Browser localStorage / Session Management
- Password Hashing (SHA-256 or bcrypt, depending on implementation)

## Project Structure
text
Login-System/
│
├── index.html
├── register.html
├── dashboard.html
├── style.css
└── script.js


## How to Run
1. Download or clone the project.
2. Open the project folder in Visual Studio Code.
3. Run the application using Live Server.
4. Register a new account.
5. Log in using the registered credentials.
6. Access the protected dashboard.
7. Click Logout to end the session.

## Security Note
This project demonstrates basic authentication concepts for educational purposes. A frontend-only implementation using localStorage or SHA-256 is not suitable for production authentication. Real-world applications should use server-side authentication, secure password hashing such as bcrypt or Argon2, and secure session management.

## Learning Outcomes
- Understanding authentication workflows.
- Implementing registration and login validation.
- Working with browser storage and sessions.
- Understanding password hashing.
- Implementing protected pages.
- Managing user login and logout functionality.

## Conclusion
This project demonstrates the basic concepts of user authentication, registration, login validation, protected access, and session management using web development technologies.
