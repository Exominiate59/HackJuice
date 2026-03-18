# Forged Review

## 1) Méthodologie :

### Etapes suivies :

1- Aller sur un objet pour y mettre une review

![complaint page](images/review_item.png)

2- Ouvrir BurpSuite pour intercepter la requête PUT

![post request](images/put_request_forged_review.png)
![post request](images/put_request_forged_review_param.png)

3- Une fois la requête interceptée, changer le paramètre "author" de la requête pour la remplacer par une autre addresse mail valide comme par exemple "admin@juice-sh.op".

![change request](images/change_request_put_forged_review.png)

4- Appuyez ensuite sur le bouton "Send" qui va renvoyer la requête

5- Une fois cette action effectuée, fermer le repeater dans BurpSuite

6- Cela va ensuite nous afficher le challenge réussi dans la page du Juice Shop

### Tools used :

- BurpSuite

## 2) Vulnerabilities :

### Name :

- Contrôle d'accès défaillant

### Composants affectés :

- Système de gestion des avis de produits

### Criticité :

- Faible

## 3) Risques :

Cette vulnérabilité permet à un attaquant d'obtenir des services payants sans effectuer de paiement.

- Publication d'avis frauduleux

- Manipulation de la réputation des produits

- Désinformation des utilisateurs

## 4) Actions :

- Mettre en place un contrôle qui permet de détecter la modification d'une requête et donc de la bloquer
