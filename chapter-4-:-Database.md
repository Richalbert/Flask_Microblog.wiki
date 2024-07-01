[source du chapitre 4](https://blog.miguelgrinberg.com/post/the-flask-mega-tutorial-part-iv-database)

Database in Flask
=================

[Flask-SQLAlchemy](https://flask-sqlalchemy.palletsprojects.com/en/3.1.x/) : is an extension for [Flask](https://flask.palletsprojects.com/) that adds support for [SQLAlchemy](https://www.sqlalchemy.org/) to your application

[Flask SQLAlchemy Quickstart](https://flask-sqlalchemy.palletsprojects.com/en/3.1.x/quickstart/#initialize-the-extension) : simplifie l'utilisation de SQLAlchemy

SQLAlchemy est un ORM

Installation
------------

Install Flask-SQLAlchemy with `pip`:

    pip install flask-sqlalchemy


Database Migrations
===================


Installation
------------

Install Flask-Migrate with `pip`:

    pip install Flask-Migrate


Flask-SQLAlchemy Configuration
==============================

`app/__init__.py`

```python
from flask import Flask
from config import Config
from flask_sqlalchemy import SQLAlchemy
from flask_migrate import Migrate

app = Flask(__name__)
app.config.from_object(Config)
db = SQLAlchemy(app)
migrate = Migrate(app, db)

from app import routes, models
```