# Bjoern's Favorite Pet

## 1) Méthodologie :

### Etapes suivies :

1- Grâce au challenge "User Credentials", on a pu exfiltrer la base de données des utilisateurs. On y trouve plusieurs adresses mail liées à Bjoern, dont une en particulier :
```txt
bjoern@owasp.org
```

2- On se rend sur la page "Forgot Password" et on entre cette adresse email.

3- La question de sécurité demandée est : **"Name of your favorite pet?"**

4- On fait une recherche OSINT sur **Bjoern Kimminich** (le créateur de OWASP Juice Shop). En cherchant sur Internet le nom de son animal de compagnie, on trouve qu'il s'appelle **Zaya**.

5- On entre `Zaya` comme réponse à la question de sécurité, puis on définit un nouveau mot de passe.

6- Cela va ensuite nous afficher le challenge réussi dans la page du Juice Shop

### Tools used :

- Navigateur web, OSINT

## 2) Vulnerabilities :

### Name :

- Question de sécurité devinable via OSINT (CWE-640)

### Composants affectés :

- Système de réinitialisation de mot de passe (Forgot Password)

- Questions de sécurité basées sur des informations personnelles trouvables en ligne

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
