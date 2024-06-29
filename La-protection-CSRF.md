##  La protection Cross Site Request Forgery

### fonctionnement de l'attaque CSRF

Cette attaque exploite la confiance qu'un site web a dans le navigateur de l'utilisateur

1. **La Victime** est connecte (et authentifie) a un site de confiance, par ex. sa banque en ligne
2. Elle ouvre un autre onglet sur **un site malveillant** tout en restant connecte a sa banque
3. le site malveillant envoie une **requete non autorisee** au site legitime, la banque, en utilisant les cookies de session de l'utilisateur, car le navigateur envoie les cookies

### la protection a travers un jeton

A chaque requete du formulaire est joint un token qui est verifie par le serveur

1. **Le serveur inclut un jeton CSRF" lorsqu'il fournit le formulaire
2. Lorsque **l'utilisateur** soumet/envoie le formulaire, le jeton est joint a la requete
3. **le serveur verifie le jeton**   

### Flask-WTF

Flask-WTF integre automatiquement la securite CSRF dans ses formulaires