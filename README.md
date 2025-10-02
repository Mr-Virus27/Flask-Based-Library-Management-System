# Flask-Based Library Management System

A full-featured web application for managing library resources, supporting user registration, secure JWT authentication, book and genre management, and workflows for both students and librarians.

---

### Table of Contents

- Project Overview
- Features
- Technologies Used
- Installation and Setup
- Project Structure
- Usage Guide
- Database Models
- JWT Authentication
- Security Measures
- Contribution
- License

---

## Project Overview

This project is designed to handle various library management tasks, including user authentication, book and genre administration, book issue and request workflows, and user feedback. It is tailored for real-world usage in educational or institutional environments and distinguishes access and permissions for students and librarians.

---

## Features

- Student and Librarian registration with validation and profile management.
- Login, secure session management, and JWT-protected endpoints.
- Full CRUD (Create, Read, Update, Delete) operations for books and genres (admin/librarian role).
- Searchable book and genre database.
- Book issuing, book returning, and request management for students.
- Feedback system: students can leave book reviews.
- CSRF protection and CORS ensured for safe client-server interactions.

---

## Technologies Used

- Python 3 and Flask
- SQLAlchemy (ORM, SQLite default)
- JWT (JSON Web Token) for authentication
- Flask-WTF (forms and validation)
- Flask-Login (user session management)
- Flask-Bcrypt (password hashing)
- Flask-CORS (cross-origin resource sharing)
- Flask-WTF CSRF (cross-site request forgery protection)

---

## Installation and Setup

1. **Clone the repository:**
git clone <repository-url>
cd <repo-directory>


2. **Install required dependencies:**
pip install flask flask_sqlalchemy flask_bcrypt flask_login flask_cors flask_wtf pyjwt


3. **Configure application (optional):**
- Edit `init.py` to modify secret keys, database URI, or other Flask settings.

4. **Initialize the database:**
- Tables are auto-generated at first run (`db.create_all()` is invoked in `init.py`).

5. **Run the application:**
python init.py


---

## Project Structure

- `init.py`: Initializes Flask app, database, JWT, login manager, CORS, and CSRF protection.
- `models.py`: SQLAlchemy ORM models for Student, Librarian, Genre, Book, BookIssue, BookRequest, Feedback.
- `forms.py`: WTForms form classes for registration, login, account updates, book/genre management, requests, and feedbacks.
- `auth_middleware.py`: JWT-based authentication middleware for API routes.
- `routes.py` (usually included but not shared): Flask route logic and controller functions.

---

## Usage Guide

### Student Workflows

- Register with unique username and email.
- Log in to manage profile, search for and request books.
- Issue and return books via librarian approval.
- Provide feedback for issued books.

### Librarian/Admin Workflows

- Register with a verified admin ID.
- Log in to admin dashboard.
- Add, update, or remove books and genres.
- View and manage book issue/return requests and submitted feedback.

---

## Database Models

- **Student:** `id`, `username`, `email`, `imagefile`, `password`, linked `bookissues` and role tag.
- **Librarian:** `id`, `username`, `email`, `adminid`, `imagefile`, `password`, manages books, genres, and book issues.
- **Genre:** Genre name, description, date created, books in this genre.
- **Book:** Title, author, language, content, release year, genre, associated librarian.
- **BookIssue:** Links books to students and librarians, with issue/return dates.
- **BookRequest:** Handles student requests for borrowing books, with duration.
- **Feedback:** Book and student-linked text feedback/review.

---

## JWT Authentication

- Token required in headers for protected API operations.
- Decorators check validity and decode JWT for role-appropriate access.
- Customized error messages for invalid or missing tokens.

---

## Security Measures

- Passwords hashed securely using Bcrypt.
- CSRF protection enabled across forms and routes.
- CORS configured for cross-domain security.
- Administrator registration protected by whitelisted admin IDs.

---

## Contribution

- Fork the repository and create a feature branch.
- Open pull requests for new features or bugfixes.
- Issues and feedback are welcome!

---

## License

This project is MIT licensed.
