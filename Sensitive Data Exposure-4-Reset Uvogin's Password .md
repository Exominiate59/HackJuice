# Reset Uvogin's Password 

## 1) Méthodologie :

### Etapes suivies :

1- Aller sur la page du changement de mot de passe via le login:

![reste page](images/reset_uvogin_password_reset_page.png)

2- On voit que sa question de sécurité est quelle est son film préférée

3- On sait que ce challenge est de l'OSINT c'est-à-dire de trouver des informations sur internet.

4- On fait donc une recherche "uvogin social media", on tombe sur un compte X avec un seul post.

5- En réponse de ce post on voit ça:

![x account](images/reset_uvogin_password_x_page.png)

6- On devine donc que le nom de son film préféré est:
```txt
Silence of the Lambs
```

7- On rentre donc cette réponse dans le formulaire et on met un nouveau mot de passe:

![validation form](images/reset_uvogin_password_validation_from.png)

8- Cela va ensuite nous afficher le challenge réussi dans la page du Juice Shop

### Tools used :

- OSINT

## 2) Vulnerabilities :

### Name :

- Faiblesse des questions de sécurités (CWE-640)

### Composants affectés :

- Système de changement des mots de passe

### Criticité :

- Élevée

## 3) Risques :

Cette vulnérabilité permet à un attaquant de changer le mot de passe de uvogin.

Les impacts possiblent incluent :

- Prise de contrôle du compte

- Usurpation d'identité

## 4) Actions :

- Mettre en place de l'authentification à multiple facteurs pour changer son mot de passe
