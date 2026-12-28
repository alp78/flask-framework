# flask-framework

A Flask starter application with user accounts. It holds the parts that most web applications need, so that a new project can start from working pages.

## Features

- Registration, sign-in and sign-out
- Password reset by e-mail, with a link that expires after ten minutes
- User profile with an avatar, a description and the date of the last visit
- Error pages 404 and 500
- Automatic reload of the page during development

## Code structure

- `main.py`: routes
- `models.py`: users and dictionaries, with SQLAlchemy
- `forms.py`: forms and their validation
- `emailbot.py`: e-mails
- `config.py`: application, database and mail settings
- `migrations/`: later changes to the tables
- `templates/` and `static/`: pages and styles
- `app.yaml`: deployment on Google App Engine

## Installation

The application was written for Python 3.7, Flask 1.0 and MySQL. `requirements.txt` lists only a part of the packages, and the others are installed by name:

```bash
git clone https://github.com/alp78/flask-framework
cd flask-framework
pip install -r requirements.txt
pip install flask-login flask-mail flask-migrate flask-wtf pymysql pyjwt livereload
```

1. Create a MySQL database.
2. Enter its address in `SQLALCHEMY_DATABASE_URI`, in `config.py`.
3. Create the tables, then start the application:

   ```bash
   export FLASK_APP=main.py
   python -c "from models import db; db.create_all()"
   flask db stamp head
   python main.py
   ```

## Settings to change before publication

- `SECRET_KEY` in `config.py` is a sample value. It signs the sessions and the password reset links, so replace it with a random one.
- The database password and the mail account belong in environment variables, not in the code.
