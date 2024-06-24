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

`$ source venv/bin/activate`

`(venv) $ _`

sous Windows

`$ venv\Scripts\activate`

`(venv) $ _`

### Install Flask in virtual envirnment

`(venv) $ pip install flask`

`(venv) $ pip freeze > requirements.txt `


# Resume

1. cloner le projet: `git clone https://github.com/Richalbert/Flask_Microblog.git`
2. se deplacer dans le projet: `cd Flask_Microblog`
3. creer un environnement virtuel: `python -m venv .venv`
4. activer l'environnement virtuel: `.venv\Scripts\activate`
5. installer les modules du projet: `pip install -r requirements.txt`
6. basculer dans Visual Studio Code: `code .`
7. ctrl+schift+p : `Python: Select Interpreter` (choisir .venv)
8. ouvrir un Terminal: `Terminal > New terminal`

# Hello world

- En Python, un sous-répertoire contenant un fichier __init__.py est considéré comme un package et peut être importé
