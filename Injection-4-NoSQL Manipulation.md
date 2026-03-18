# NoSQL Manipulation

## 1) Méthodologie :

### Etapes suivies :

1- Aller sur un objet pour y mettre une review

![complaint page](images/review_item_nosql.png)

2- Une fois la review faite, on clique dessus pour la modifier

![edit review](images/edit_review.png)

3- Lorsque l'on remplace le texte et qu'on clique sur le bouton "Submit", on obtient une requête PATCH comme suivant:

![patch request](images/nosql_manipulation_patch_request.png)
![patch request](images/nosql_manipulation_request_param.png)

4- En modifiant la requête comme suivant et en appuyant sur le bouton "Send", on retrouve comme réponse toutes les reviews qui ont étaient écrite sur le site

![response request](images/nosql_manipulation_response_request.png)

5- Une fois cette action effectuée, fermer le repeater dans BurpSuite

6- Cela va ensuite nous afficher le challenge réussi dans la page du Juice Shop

### Tools used :

- BurpSuite

## 2) Vulnerabilities :

### Name :

- Injection NoSQL (NoSQL Injection - CWE-943)

### Composants affectés :

- Base de données NoSQL

- API de gestion des reviews

### Criticité :

- Élevée

## 3) Risques :

Cette vulnérabilité permet à un attaquant de manipuler des requêtes envoyées à la base de données et d'accéder à des informations sensibles.

Les impacts possiblent incluent :

- Accès non autorisé à l'ensemble des des données

- Fuite de données sensibles

- Modification ou suppression de données

## 4) Actions :

- Filtrer strictement les entrées NoSQL utilisateurs côtés serveur ($ne, $gt, ...)
