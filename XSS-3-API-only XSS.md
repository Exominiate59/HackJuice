# API-only XSS

## 1) Méthodologie :

### Etapes suivies :

1- On sait qu'il existe un endpoint /api/Products trouvé dans le code source du main.js. Avec cela on va faire une requête PUT en mettant un id après pour pouvoir récupérer le contenu complet d'un objet:

![simple request put](images/api-only_xss_simple_request.png)

2- On voit bien qu'ici on obtient le contenu de l'objet

3- On voit bien qu'il y a un champ description dans la réponse, on va essayer de le modifier pour mettre l'injection xml:

![validation request](images/api-only_xss_validation_request.png)

4- Cela va ensuite nous afficher le challenge réussi dans la page du Juice Shop

### Tools used :

- BurpSuite, XSS

## 2) Vulnerabilities :

### Name :

- Injection XSS

### Composants affectés :

- Système de gestion des produits

### Criticité :

- Élevée

## 3) Risques :

Cette vulnérabilité permet à un attaquant d'éxecuter du code malveillant côté client.

Les impacts possiblent incluent :

- Vol de cookies de sessions

- Éxecution de scripts malveillants

## 4) Actions :

- Vérifier les caractères envoyés et valider seulement si c'est des alphanumérique (pas de <> ou de =,...)
