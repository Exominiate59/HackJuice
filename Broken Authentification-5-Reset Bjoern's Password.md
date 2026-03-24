# Reset Bjoern's Password

## 1) Méthodologie :

### Etapes suivies :

1- On se rend sur la page "Forgot Password" et on entre l'email de Bjoern :
```txt
bjoern@owasp.org
```

2- La question de sécurité demandée est : **"What's your postal code?"** (code postal)

3- En faisant une recherche OSINT sur **Bjoern Kimminich**, on trouve facilement sur Facebook qu'il vient de **Uetersen** en Allemagne. Le code postal actuel est `25436`, mais cette réponse ne fonctionne pas.

4- En cherchant les anciens codes postaux allemands d'avant la réunification, on trouve le site :
```txt
https://www.alte-postleitzahlen.de/uetersen
```

5- Ce site nous indique que l'ancien code postal de Uetersen (Allemagne de l'Ouest, avant la réunification) était :
```txt
West-2082
```

6- On entre `West-2082` comme réponse à la question de sécurité, puis on définit un nouveau mot de passe.

7- Cela va ensuite nous afficher le challenge réussi dans la page du Juice Shop

### Tools used :

- Navigateur web, OSINT, Facebook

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
