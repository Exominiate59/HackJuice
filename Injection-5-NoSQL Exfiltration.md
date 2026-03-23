# NoSQL Exfiltration

## 1) Méthodologie :

### Etapes suivies :

1- On sait grâce à un présédent challenge que l'endpoint suivant est vulnérable:
```txt
/rest/track-order/id
```

2- On ouvre BurpSuite pour intercepter une requête lorsque nous essayons de réucupérer le "track order". Pour cela, allez sur l'onglet "Order History"

![order history](images/nosql_exfiltration_track_order.png)

3- Ensuite, cliquez sur le bouton en forme de camion pour accéder à la "track order", cela nous donne la requête suivante:

![request get](images/nosql_exfiltration_request_get.png)

4- En changeant un peu la requête pour y tester des injections sql, on peut tenter de faire ça:

![bad request](images/nosql_exfiltration_bad_request.png)

5- On test donc une autre syntaxe pour voir si on obtient des meilleurs résultats:

![double request](images/nosql_exfiltration_double.png)

6- On a maintenant un meilleur résultat car ça reconnait quand même qu'on essaye d'accéder à des données mais la formulation n'est pas bonne.

7- On essaye donc de faire un payload qui va nous dire qu'on renvoie true tout le temps pour la requête donc que ça nous renvoie toute la liste des track order. Le payload est le suivant:
```sql
‘ || true || ‘
```
Pour des soucis de compréhension de l'url nous encodons ce payload qui va donner ceci:
```txt
%27%20%7C%7C%20true%20%7C%7C%20%27
```
On l'envoie dans l'url et on obtient ça comme réponse:

![validation request](images/nosql_exfiltration_request_validation.png)

8- Cela va ensuite nous afficher le challenge réussi dans la page du Juice Shop

### Tools used :

- BurpSuite, NoSQL

## 2) Vulnerabilities :

### Name :

- Injection NoSQL (CWE-943)

### Composants affectés :

- Système de récupération des commandes

### Criticité :

- Moyenne

## 3) Risques :

Cette vulnérabilité permet un accès à des données sensibles sans autorisation

Les impacts possiblent incluent :

- Exfiltration de données utilisateurs

- Accès à l'historique de commande

## 4) Actions :

- Vérifier les caractères envoyés et valider seulement si c'est des alphanumérique (pas de | ou de ')
