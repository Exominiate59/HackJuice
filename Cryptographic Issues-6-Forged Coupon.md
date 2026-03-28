# Forged Coupon

## 1) Méthodologie :

### Etapes suivies :

1- Le but de ce challenge est de fabriquer un coupon de réduction qui nous donne 80% de réduction

2- Dans un autre challenge, nous avons retrouvé le fichier avec les dépendances de l'application, c'est le fichier suivant:
```txt
package.json.bak
```

3- On se doute bien que les coupons sont encodés d'une certaine manière. Alors on cherche dans ce fichier une dépendance qui pourrait encoder et décoder des phrases et on trouve ceci:
```txt
"z85": "~0.0"
```

4- Z85 est un outil qui permet d'encoder des phrases. Maintenant, pour trouver vers quelle format sont créer les coupons nous allons utilisés un décodeur en ligne avec un coupon que nous avons récupérer dans le fichier qui se trouve dans le répertoire /ftp:
```txt
coupons_2013.md.bak
```

5- Voici le coupon que nous allons utilisé pour comprendre le fonctionnement de l'encodage:
```txt
n<MibgC7sn
```

6- Ce qui nous donne ça comme résultat:

![coupon decode](images/forged_coupon_decode_coupon.png)

7- On voit bien donc que le format est le suivant:
```txt
MOISANNEE-POURCENTAGE
```

8- Grâce à ce que l'on vient de découvrir nous allons donc forger notre propre coupon qui va nous donner 80% de réduction:

![encoded coupon](images/forged_coupon_encoded_coupon.png)

9- Maintenant, nous allons aller dans notre panier et cliquer sur le bouton "Checkout". Ensuite, quand vient le moment de rentrer le coupon vous rentrez le coupon obtenu avec l'encodage:

![add coupon](images/forged_coupon_add_coupon.png)
![valid coupon](images/forged_coupon_valid_coupon.png)

10- Continuez ensuite le processus de payement jusqu'au bout.

11- Cela va ensuite nous afficher le challenge réussi dans la page du Juice Shop

### Tools used :

- Z85

## 2) Vulnerabilities :

### Name :

- Faible encodage

### Composants affectés :

- Systèmes de réductions via les coupons

### Criticité :

- Élevée

## 3) Risques :

Cette vulnérabilité permet à un attaquant de manipuler les coupons pour obtenir des articles gratuitement.

Les impacts possiblent incluent :

- Perte financière directe

- Abus massif des promotions

## 4) Actions :

- Signer les coupons avec hmac qui permet d'avoir une plus grande sécurité
