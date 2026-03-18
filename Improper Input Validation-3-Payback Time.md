# Payback Time

## 1) Méthodologie :

### Etapes suivies :

1- Si nous allons voir dans notre panier et qu'on a un objet en plus d'un exemplaire. On remarque que si on intercepte les requêtes on a une requête PUT qui est envoyé comme suivant

2- Pour cela, on ouvre l'onglet Network / DevTools (CTRL + MAJ + E) pour intercepter la requête:

![request](images/payback_time_request.png)

3- Modifier la requête pour mettre un nombre négatif:

![validation request](images/payback_time_request_validation.png)

4- Cela nous renvoie alors comme réponse une quantité négatif qui fait de nous une personne riche.

5- Cela va ensuite nous afficher le challenge réussi dans la page du Juice Shop

### Tools used :

- Network / DevTools

## 2) Vulnerabilities :

### Name :

- Manipulation de quantité négative

### Composants affectés :

- Logique de calcul des prix

- Système de gestions des paniers

### Criticité :

- Moyenne

## 3) Risques :

Cette vulnérabilité permet à un attaquant de manipuler les montants financiers de l'application.

Les impacts possiblent incluent :

- Perte financière directe

- Corruption des données des commandes

## 4) Actions :

- Vérifier que si le paramètre quantity est négatif alors on le met à zero, par exemple on pourrait faire une chose dans le style:
```js
const nbQuantity = getQuantity(quantity);

if (nbQuantity <== 0) {
    nbQuantity = 0;
}
```
