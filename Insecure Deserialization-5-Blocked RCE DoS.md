# Blocked RCE DoS

## 1) Méthodologie :

### Etapes suivies :

1- On trouve l'endpoint suivant:
```txt
/api-docs
```

![api-docs](images/blocked_rce_dos_api-docs.png)

2- On clique sur la bouton "Authorize" pour rentrer le token de la page du "Juice Shop" classique.

![token](images/blocked_rce_dos_token.png)

3- On récupère le token depuis la page de base

![token](images/blocked_rce_dos_token_download.png)

4- Quand on clique sur order on peut voir qu'on peut envoyer une requête avec des paramètres prédéfinis:

![orders](images/blocked_rce_dos_orders_base.png)

5- On clique donc sur le bouton "Try it out" et ensuite sur le bouton "Execute":

![orders](images/blocked_rce_dos_execute_command.png)

6- On obtient la réponse suivante:

![response orders](images/blocked_rce_dos_response.png)

7- Maintenant ce qu'on va faire c'est de tenter de modifier cette requête pour y injecter un DoS qui veut dire que l'on va envoyer une commande permettant de faire une boucle infinie au serveur:

![dos function](images/blocked_rce_dos_function.png)

8- On appuie ensuite sur le bouton "Execute" et ça nous donne le message suivant:

![error message](images/blocked_rce_dos_error_message.png)

9- Cela va ensuite nous afficher le challenge réussi dans la page du Juice Shop

### Tools used :

- Network Tools, JavaScript

## 2) Vulnerabilities :

### Name :

- DoS

### Composants affectés :

- API avec endpoint /orders

### Criticité :

- Élevée

## 3) Risques :

Cette vulnérabilité permet à un attaquant de perturber le fonctionnement du serveur.

Les impacts possiblent incluent :

- Déni de service (DoS)

- Indisponibilité de l'application

## 4) Actions :

- Limiter le nombre de requête faite par l'utilisateur
