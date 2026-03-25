# Change Bender's Password

## 1) Méthodologie :

### Etapes suivies :

1- Se connecter au compte de Bender (grâce à l'injection SQL `bender@juice-sh.op'--` ou via le mot de passe réinitialisé précédemment).

2- Aller sur la page "Change Password" du profil.

3- Ouvrir BurpSuite pour intercepter la requête. On voit que le changement de mot de passe se fait via un GET :
```txt
GET /rest/user/change-password?current=test@&new=test@&repeat=test@
```

4- On remarque que le paramètre `current` (mot de passe actuel) est envoyé dans l'URL. En le supprimant simplement de la requête, le serveur ne vérifie pas l'ancien mot de passe :
```txt
GET /rest/user/change-password?new=slurmCl4ssic&repeat=slurmCl4ssic
```

5- Le serveur accepte la requête et change le mot de passe sans vérifier l'ancien. Le mot de passe de Bender est maintenant `slurmCl4ssic`.

![burp bender password](images/change_bender_password_burp.png)

6- Cela va ensuite nous afficher le challenge réussi dans la page du Juice Shop

### Tools used :

- BurpSuite

## 2) Vulnerabilities :

### Name :

- Broken Authentication (CWE-620)

### Composants affectés :

- Endpoint de changement de mot de passe (/rest/user/change-password)

- Absence de vérification obligatoire du mot de passe actuel

- Utilisation d'une méthode GET pour une opération sensible

### Criticité :

- Critique

## 3) Risques :

Cette vulnérabilité permet à un attaquant de changer le mot de passe d'un utilisateur sans connaître l'ancien mot de passe

Les impacts possibles incluent :

- Prise de contrôle définitive de comptes utilisateurs

- Le mot de passe actuel n'est jamais vérifié si le paramètre `current` est omis

- Les mots de passe transitent en clair dans l'URL (méthode GET), visibles dans les logs serveur et l'historique du navigateur

## 4) Actions :

- Utiliser une méthode POST pour les opérations de changement de mot de passe

- Rendre obligatoire la vérification du mot de passe actuel côté serveur

- Ne jamais transmettre de données sensibles via des paramètres GET
