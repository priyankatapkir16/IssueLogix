# Issue Tracker

A Flask-based issue tracking app with role-based access for admins, employees, and users, plus real-time notifications and PWA support.

## Features
- Role-based access for admin, employee, and user
- Issue CRUD and assignment workflows
- Real-time notifications with Flask-SocketIO
- Progressive Web App support

## Tech Stack
- Flask
- SQLAlchemy
- Flask-SocketIO
- SQLite

## Setup
1. Clone the repository
2. Create and activate a virtual environment
   - `python -m venv venv`
   - `venv\Scripts\activate`
3. Install dependencies
   - `pip install -r requirements.txt`
4. Create a local environment file
   - Copy `.env.example` to `.env`
   - Set `SECRET_KEY` to a secure value
5. Run the app
   - `python app.py`

## Demo Login Credentials
These are demo-only credentials for local testing:
- Admin: `admin` / `admin123`
- Employee: `employee1` / `emp123`
- User: `user1` / `user123`

## Screenshots
Add screenshots here when available.
