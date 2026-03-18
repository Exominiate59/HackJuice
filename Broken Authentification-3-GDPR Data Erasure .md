# GDPR Data Erasure

## 1) Méthodologie :

### Etapes suivies :

1- Le but de ce challenge est de s'identifier en tant q'un utilisateur qui n'existe pas

2- Dans un autre challenge, heureusement, nous avons vu comment récupérer toute le contenu de la base de donnée avec l'url suivante :
```txt
https://ctf.juice.cyber.epitest.eu/rest/products/search?q=%27))+UNION+SELECT+password,email,role,id,5,6,7,8,9+FROM+Users+--
```

![all db](images/all_db.png)

3- Dans cette liste on voit un utilisateur qui n'apparait dans le /administration quand un utilisateur est connecté avec un rôle admin.
Alors on se dit que c'est peut être ce compte, on va tester ça.

4- On rentre donc l'email de "Chris" est comme on ne connait pas son mot de passe, on sait que grâce à un autre challenge la partie login est vulnérable au injection sql il nous suffit de faire ça:

![chris account registration](images/chris_account_registration.png)

En mot de passe on peut mettre ce qu'on veut ça serai ignorer grâce à l'injection dans l'email.

5- Cela va ensuite nous afficher le challenge réussi dans la page du Juice Shop

### Tools used :

- SQL

## 2) Vulnerabilities :

### Name :

- Inejction SQL (CWE-89)

### Composants affectés :

- Base de données utilisateurs

- Système d'authentification

### Criticité :

- Élevée

## 3) Risques :

Cette vulnérabilité permet à un attaquant de se connecter en tant que n'importe quelle autre utilisateur.

Les impacts possiblent incluent :

- Fuite de données personnelles

- Accès non autorisé à des comptes utilisateurs

## 4) Actions :

- Suppriemr définitivement un utilisateur au lieu de le conserver dans la base de donnée

- Vérifier que l'email ne contient pas les caractères suivants " '-- "
