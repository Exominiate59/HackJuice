# Extra Language

## 1) Méthodologie :

### Etapes suivies :

1- On voit que dans l'accueil on peut changer la language

![customer feedback](images/all_language.png)

2- Nous savons que le language en question n'est pas un language de la liste (ça serai trop simple), alors on décide d'intercepter la requête pour voir les paramètres, ce qui nous donne ceci:

![customer feedback](images/extra_language_get_request.png)

3- On voit que dans la requête le GET est l'url suivante : /assets/i18n/fr_FR.json.
Le fr_FR correspondant au language choisit

4- Dans un challenge précédent on avait trouvé une référence à Star Trek. Ici, ça peut être une bonne piste, on regarde les languages dans Star Trek. On trouve "tlhIngan", on change donc le language dans l'url en /assets/i18n/tlh_AA.json

![request response](images/extra_language_response_request.png)

5- Pourquoi tlh et AA ? tlh est l'abréviation du language et AA la région mais ici il n'y a pas de région donc par défaut c'est AA.

6- Cela va ensuite nous afficher le challenge réussi dans la page du Juice Shop

### Tools used :

- BurpSuite, Web

## 2) Vulnerabilities :

### Name :

- Validation insuffisante des entrées

### Composants affectés :

- Système de gestions des langues

### Criticité :

- Faible

## 3) Risques :

Cette vulnérabilité permet à un attaquant de manipuler les paramètres de langue de l'application

Les impacts possiblent incluent :

- Accès à des fonctionnalités cachées

- Exposition de contenus non finalisés ou internes

## 4) Actions :

- Appliquer une valeur de langue par défaut si on donne une langue différente de celle dans la liste sur l'application
