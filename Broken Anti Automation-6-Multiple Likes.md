# Multiple Likes

## 1) Méthodologie :

### Etapes suivies :

1- Aller sur la page d'accueil, plus précisement sur un objet qui contient des reviews que nous avons pas liker.

![green smoothie](images/multiple_likes_green_smoothie.png)

2- On ouvre ensuite BurpSuite pour nous aider à intercepter cette requête quand on va liker le produit. Voici la requête reçu:

![request post](images/multiple_likes_post_request.png)
![request post](images/multiple_likes_post_request_param.png)

3- Ici, dans la requête, nous voyons qu'on récupère un id que l'on va garder sous la main pour plus tard
```txt
LXjkM8epbZJqhFP55
```

4- Après cela, nous allons nous connecter en tant qu'un autre utilisateur. Pour l'exemple on peut prendre amy:

![login aym](images/multiple_likes_amy_login.png)

5- Quand nous sommes connecter en tant que amy, nous allons liker un autre objet et intercepter cette nouvelle requête:

![new item like](images/multiples_likes_new_item_like.png)

6- Nous voyons ici que l'id a changé car c'est un autre objet que nous avons liké, ce n'est plus celui du début "Green Smoothie".

7- Nous savons que dans BurpSuite il est possible de faire un groupe de requête pour les envoyer ensemble soit à la suite ou soit en même temps. Ce qui va nous intéresser et d'essayer de le faire en même temps pour liker plusieurs fois le même objet:

8- Pour cela faites un clic droit sur la requête:

![groupe](images/multiples_likes_clic_droit.png)

9- Ensuite, cliquez sur "Add tab to group", puis, créez un groupe avec le nom que vous souhaitez.

10- Une fois que le groupe est créer, vous faites un clic droit sur la requête et vous cliquez sur "Duplicate tab". Vous la dupliquez au moins 2 fois:

![duplicate tab](images/multiple_likes_duplicate_tab.png)

11- Une fois la requête dupliquée, vous reprenez l'id du début et on le remplace dans toutes les requêtes:

![change param](images/multiple_likes_change_param.png)

12- Ensuite, à droite du bouton "Send", il y a un menu déroulant, cliquez dessus. Vous avez trois nouvelles possiblité:

![send request](images/multiple_likes_send_request.png)

13- Celle qui nous intéresse est "Send group in parallel" car elle va envoyer les trois requêtes en même temps donc ça va nous liker l'objet trois fois. On clique dessus et on clique sur "Send".

14- On reçoit la réponse suivante qui nous montre qu'admin l'a déjà liker (le test du début pour récupérer l'id) et que amy l'a aussi liker avec ses 3 requêtes ce qui donne bien la variable likesCount à 4:

![response request](images/multiple_likes_response.png)

15- Cela va ensuite nous afficher le challenge réussi dans la page du Juice Shop

### Tools used :

- BurpSuite

## 2) Vulnerabilities :

### Name :

- Condition de concurrence (CWE-362)

### Composants affectés :

- Système de gestions des likes

### Criticité :

- Moyenne

## 3) Risques :

Cette vulnérabilité permet à un attaquant de manipuler les données d'un objet sur l'application.

Les impacts possiblent incluent :

- Manipulation de la popularité des données

- Falsification des avis utilisateurs

## 4) Actions :

- Faire une vérification qui compte le nombre de personnes ayant liker car dans la réponse on voit bien qu'il y a un tableau avec les personnes ayant liker et mettre à jour la valeur du likesCount en conséquence.
