# Login Bender

## 1) Méthodologie :

### Etapes suivies :

1- Aller sur la page de login:

![login page](images/login_page.png)

2- Dans le champ email, entrer le payload suivant :
```txt
bender@juice-sh.op'--
```

3- Dans le champ mot de passe, entrer n'importe quelle valeur (ex: "test")

4- Le payload fonctionne de la manière suivante :
- `bender@juice-sh.op` est l'adresse email du compte de Bender
- `'` ferme la chaîne de caractères dans la requête SQL
- `--` commente le reste de la requête SQL, ce qui ignore complètement la vérification du mot de passe

La requête SQL côté serveur ressemble à :
```sql
SELECT * FROM Users WHERE email='bender@juice-sh.op'--' AND password='...'
```
Tout ce qui se trouve après `--` est ignoré, donc le mot de passe n'est jamais vérifié.

5- Cela va ensuite nous afficher le challenge réussi dans la page du Juice Shop

### Tools used :

- Navigateur web, SQL

## 2) Vulnerabilities :

### Name :

- Injection SQL (CWE-89)

### Composants affectés :

- Système d'authentification

- Champ email de la page de login transmis sans validation ni échappement

### Criticité :

- Critique

## 3) Risques :

Cette vulnérabilité permet à un attaquant de se connecter à n'importe quel compte sans connaître le mot de passe

Les impacts possibles incluent :

- Contournement complet de l'authentification

- Accès non autorisé à n'importe quel compte utilisateur

- Usurpation d'identité

## 4) Actions :

- Utiliser exclusivement des requêtes paramétrées (prepared statements) pour l'authentification

- Ne pas concaténer les entrées utilisateurs directement dans les requêtes SQL
