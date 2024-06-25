# Comment Python gère ses modules et packages

soit le fichier ** app/__init__.py**

![image](https://github.com/Richalbert/Flask_Microblog/assets/40654401/83d7740a-4417-4e1a-95e6-f969c74d6f4d)

il y a le **package app** et il y a l'**instance app**

1. le package app

> - le **dossier app** contient le fichier **__init__.py** et cela dit a Python de considérer ce dossier comme un package

2. l'instance app

> - c'est un objet de la classe Flask
> - le constructeur recoit __name__ pour signaler ou se trouve les fichiers templates, static par exemple

3. Precision entre module et package

> - on ecrit: `from <package> import <module>`
> - un module est un **fichier** contenant des classes, des fonctions, des variables
> - un package est un **dossier **contenant le fichier __init__.py qui peut contenir des modules ou sous repertoires

![image](https://github.com/Richalbert/Flask_Microblog/assets/40654401/79cb02d8-a6ec-4fd6-9532-0da3bbc0bfa6)


- par exemple, ici **app **et un package (car contient le fichier __init__.py) qui contient les modules **routes.py** et **models.py**