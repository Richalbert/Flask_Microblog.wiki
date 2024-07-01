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

Database Models
===============

- les donnees de la bdd sont representees par des classes
- l'ORM se charge des traductions en tables

[la modelisation avec looping-mcd](https://www.looping-mcd.fr/)

![image](https://github.com/Richalbert/Flask_Microblog/assets/40654401/445add01-30af-4383-bb5b-4be70d668ec3)

`app/models.py`

```python
from typing import Optional
import sqlalchemy as sa
import sqlalchemy.orm as so
from app import db

class User(db.Model):
    id: so.Mapped[int] = so.mapped_column(primary_key=True)
    username: so.Mapped[str] = so.mapped_column(sa.String(64), index=True, unique=True)
    email: so.Mapped[str] = so.mapped_column(sa.String(120), index=True, unique=True)
    password_hash: so.Mapped[Optional[str]] = so.mapped_column(sa.String(256))

    def __repr__(self):
        return '<User {}>'.format(self.username)
```

- la classe User herite de `db.Model`, la classe de base de tous les models SQLAlchemy
- la classe definit plusieurs champs, id, username, ... comme variables de classe
- qui seront les colonnes de la table User
