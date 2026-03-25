# Reset Bender's Password

## 1) Méthodologie :

### Etapes suivies :

1- On se rend sur la page "Forgot Password" et on entre l'email de Bender :
```txt
bender@juice-sh.op
```

2- La question de sécurité demandée est : **"Company you first worked for as an adult?"** (la première entreprise où il a travaillé)

3- Bender est une référence au personnage de **Futurama**. En faisant des recherches sur Internet, on trouve que Bender a travaillé dans une "suicide booth", mais ce n'est pas la bonne réponse.

4- En approfondissant les recherches, on découvre que Bender a grandi dans un **Stop'n'Drop** (une usine de robots dans Futurama) qui est aussi l'endroit où il a commencé à travailler.

5- On entre `Stop'n'Drop` comme réponse à la question de sécurité, puis on définit un nouveau mot de passe.

6- Cela va ensuite nous afficher le challenge réussi dans la page du Juice Shop

### Tools used :

- Navigateur web, OSINT

## 2) Vulnerabilities :

### Name :

- Question de sécurité devinable via OSINT (CWE-640)

### Composants affectés :

- Système de réinitialisation de mot de passe (Forgot Password)

- Questions de sécurité basées sur des informations de personnages fictifs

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
