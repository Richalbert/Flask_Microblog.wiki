[Source du chapitre 3](https://blog.miguelgrinberg.com/post/the-flask-mega-tutorial-part-iii-web-forms)

## l'extension Flask-WTF

[Quickstart](https://flask-wtf.readthedocs.io/en/1.2.x/quickstart/)

- cette extension integre la bibliotheque WTForms avec Flask
- WTForms est une bibliotheque de formulaires

On definit les formulaires en Python, et 
- Flask-WTF genere automagiquement le HTML
- verifie et valide les donnees saisies



## Creation de formulaire

1. **Definir le formulaire** en creant une classe qui herite de FlaskForm

> - ex: `class LoginForm(FlaskForm)`

2. **Ajouter des champs** au formulaire avec les champs predefinis de WTForms

> - ex: `username = StringField('Username', validators=[DataRequired()])`

3. **Des validateurs** permettent de verifier les donnees saisie par l'utilisateur


## Utiliser le formulaire dans une vue

## Creer un template pour le formulaire


## Resume

1. le formulaire est defini dans **forms.py**
2. la vue **login** traite les requetes GET et POST
3. le template **login.html** affiche le formulaire

## la securite

- via le fichier __init__.py
- la protection Cross-Site Request Forgery evite les attaque CSRF


