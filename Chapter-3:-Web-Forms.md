## l'extension Flask-WTF

[Quickstart](https://flask-wtf.readthedocs.io/en/1.2.x/quickstart/)

- cette extension integre la bibliotheque WTForms avec Flask
- WTForms est une bibliotheque de formulaires

On definit les formulaires en Python, et 
- Flask-WTF genere automagiquement le HTML
- verifie et valide les donnees saisies

## Creation de formulaire

1. Definir le formulaire: il suffit de creer une classe qui herite de FlaskForm
2. Ajouter les champs: on utilise les champs predefinis de WTForms
3. Des validateurs permettent de verifier les donnees saisie par l'utilisateur

