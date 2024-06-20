# How to create web applications with [Python](https://python.org/) and the [Flask](http://flask.pocoo.org/) framework.

# First : How to set up a Flask project

## Installing Python

- download an installer from the [Python official website](http://python.org/download/)

## Installing Flask

- The official Python package repository is called [PyPI](https://pypi.python.org/pypi) Python Package Index 
- With a tool called pip, it is very simple to install a package from PyPI  


### Creer le repertoire du projet

`$ mkdir microblog`

`$ cd microblog`

### Creer un environnement virtuel et l'activer

`$ python3 -m venv .venv`

sous Linux

.v`$ source venv/bin/activate`

`(venv) $ _`

sous Windows

`$ venv\Scripts\activate`

`(venv) $ _`

### Install Flask in virtual envirnment

`(venv) $ pip install flask`

`(venv) $ pip freeze > requirements.txt `
