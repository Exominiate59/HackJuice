# Manipulate Basket

## 1) Méthodologie :

### Etapes suivies :

1- Quand on rajoute un objet dans notre panier, on voit que ça fait une requête PUT.

2- On décide donc de l'intercépter:

![request interception](images/manipulate_basket_request_put.png)
![request interception](images/manipulate_basket_request_put_param.png)

3- Si on la renvoie comme ça on obtient ça comme réponse:

![response request](images/manipulate_basket_response.png)

4- On voit ici qu'il y a un paramètre dans la réponse appelée BasketId. Étant connecté en tant qu'admin j'ai le numéro 1, mais on peut changer ce paramètre comme ceci pour ajouter un objet dans le panier d'un autre utilisateur:

![change param request](images/manipulate_basket_request_change_param.png)

5- Cela va ensuite nous afficher le challenge réussi dans la page du Juice Shop

### Tools used :

- BurpSuite

## 2) Vulnerabilities :

### Name :

- Contrôle d'accès défaillant

### Composants affectés :

- API de gestions des commandes

- Système de gestions des paniers

### Criticité :

- Moyenne

## 3) Risques :

Cette vulnérabilité permet à un attaquant d'intéragir avec les paniers d'autres utilisateurs.

Les impacts possiblent incluent :

- Modification du panier d'un autre utilisateur

- Atteinte à l'intégriter des données

## 4) Actions :

- Vérifier que le paramètre BasketId appartient bien à l'utilisateur connecté
