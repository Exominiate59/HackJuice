# Deluxe Fraud

## 1) Méthodologie :

### Etapes suivies :

1- Aller sur la page pour souscrire un abonnement deluxe

![complaint page](images/deluxe_image.png)

2- Ouvrir BurpSuite pour intercepter la requête POST

![post request](images/post_request_deluxe.png)
![post request](images/post_request_deluxe_param.png)

3- Une fois la requête interceptée, changer le paramètre "paymentMode" de la requête pour la remplacer par une chaine de caractères vide.

![change request](images/change_request_deluxe.png)

4- Appuyez ensuite sur le bouton "Send" qui va renvoyer la requête

5- Une fois cette action effectuée, fermer le repeater dans BurpSuite

6- Cela va ensuite nous afficher le challenge réussi dans la page du Juice Shop

### Tools used :

- BurpSuite

## 2) Vulnerabilities :

### Name :

- Validation insuffisante des entrées (CWE 20)

### Composants affectés :

- Système de payement

- Gestion des abonnements des utilisateurs

### Criticité :

- Élevée

## 3) Risques :

Cette vulnérabilité permet à un attaquant d'obtenir des services payants sans effectuer de paiement.

- Contournement du système de payement

- Accès non autorisé à des fonctionnalités premium

- Abus de services payants

## 4) Actions :

- Utiliser un système de payement sécurisé (confirmation du paiement par le système de paiement)
