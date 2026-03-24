# Reset Jim's Password

## 1) Méthodologie :

### Etapes suivies :

1- En regardant les reviews laissées par Jim sur le shop, on trouve des indices sur son identité :

![review Jim](images/Jim_review1.png)
![review Jim](images/Jim_review2.png)
![review Jim](images/Jim_review3.png)


2- Les références (Starfleet, Bones, tricorder, replicator) pointent vers l'univers de **Star Trek**. Jim est donc une référence à **James T. Kirk**, capitaine de l'USS Enterprise.

3- On se rend sur la page "Forgot Password" et on entre l'email de Jim :
```txt
jim@juice-sh.op
```

4- La question de sécurité demandée est : **"What is your elder sibling's middle name?"** (le prénom du milieu de son frère aîné)

5- Après une recherche sur Internet, on découvre que James T. Kirk a un frère qui s'appelle **George Samuel Kirk Jr.**

6- On entre `Samuel` comme réponse à la question de sécurité, puis on définit un nouveau mot de passe.

7- Cela va ensuite nous afficher le challenge réussi dans la page du Juice Shop

### Tools used :

- Navigateur web, OSINT

## 2) Vulnerabilities :

### Name :

- Question de sécurité devinable via OSINT (CWE-640)

### Composants affectés :

- Système de réinitialisation de mot de passe (Forgot Password)

- Questions de sécurité basées sur des informations personnelles

### Criticité :

- Élevée

## 3) Risques :

Cette vulnérabilité permet à un attaquant de réinitialiser le mot de passe d'un utilisateur en devinant la réponse à sa question de sécurité grâce à des informations publiques

Les impacts possibles incluent :

- Prise de contrôle de comptes utilisateurs

- Accès non autorisé aux données personnelles

- Usurpation d'identité

## 4) Actions :

- Ne pas utiliser de questions de sécurité dont les réponses sont trouvables publiquement

- Privilégier des méthodes de réinitialisation par email ou par 2FA
