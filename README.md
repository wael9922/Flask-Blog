# Flask Blog

A full-featured blog web application built with **Flask**. This project was originally created by following **Corey Schafer's Flask Tutorial Series** as a learning exercise and has since been extended with additional features and improvements.

The project demonstrates the development of a complete Flask application using best practices such as application packages, Blueprints, database migrations, authentication, and responsive templates.

---

## Features

### Authentication

* User registration
* User login and logout
* Password hashing
* Password reset via email

### User Profiles

* Update username and email
* Upload and update profile pictures
* View posts by a specific user

### Blog Posts

* Create posts
* Edit posts
* Delete posts
* View individual posts
* Paginated homepage

### Application Structure

* Flask Blueprints
* Jinja2 templates
* Template inheritance
* Flash messages
* Custom error pages (404 & 403)

### Database

* SQLAlchemy ORM
* Flask-Migrate (Alembic)
* SQLite database

### Security

* CSRF protection
* Password hashing
* Login required for protected pages


---

## Technologies Used

* Python
* Flask
* Flask-SQLAlchemy
* Flask-Login
* Flask-WTF
* Flask-Mail
* Flask-Bcrypt
* Flask-Migrate
* SQLAlchemy
* SQLite
* HTML5
* CSS3
* Bootstrap
* Jinja2

---

## Project Structure

```text
flask-blog/
│
├── run.py
├── requirements.txt
│
├── flaskblog/
│   ├── __init__.py
│   ├── models.py
│   ├── config.py
│   ├── users/
│   ├── posts/
│   ├── main/
│   ├── errors/
│   ├── static/
│   └── templates/
│
└── README.md
```

---

## Installation

Clone the repository:

```bash
git clone https://github.com/wael9922/flask-blog.git
```

Move into the project directory:

```bash
cd flask-blog
```

Create a virtual environment:

```bash
python -m venv venv
```

Activate the virtual environment.

**Windows**

```bash
venv\Scripts\activate
```

**Linux/macOS**

```bash
source venv/bin/activate
```

Install the required packages:

```bash
pip install -r requirements.txt
```

Run the application:

```bash
python run.py
```

Open your browser and visit:

```
http://127.0.0.1:5000
```

---

## What I Learned

This project helped me gain practical experience with:

* Flask application architecture
* Blueprints
* Routing and Views
* Jinja2 templating
* SQLAlchemy ORM
* Database migrations
* User authentication
* Flask extensions
* Form validation
* Image uploads
* Pagination
* Error handling
* Email integration
* Writing maintainable Flask applications

---

## Acknowledgements

This project was originally built by following the excellent **Flask Tutorial Series** by **Corey Schafer** for educational purposes.

After completing the tutorial, I continued improving the application by implementing additional features and using it to deepen my understanding of Flask development.

Special thanks to Corey Schafer for creating one of the best free Flask learning resources available.

---

## Future Improvements

* Add automated tests
* Docker support
* REST API
* Full-text search
* User roles and permissions
* Comment system
* Likes and reactions
* Rich text editor
* Deployment with PostgreSQL


