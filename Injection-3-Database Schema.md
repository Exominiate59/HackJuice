# Database Schema

## 1) Méthodologie :

### Etapes suivies :

1- Quand on fait une recherche dans le site on voit que l'endpoint de recherche de produits et il est vulnérable aux injections SQL:
```txt
/rest/products/search?q=
```

2- On construit un payload UNION SELECT pour exfiltrer le schéma complet de la base de données. Le but est de récupérer la définition de toutes les tables.

3- On met le payload suivant dans la barre de recherche :
```txt
https://ctf.juice.cyber.epitest.eu/rest/products/search?q=')) UNION SELECT sql,NULL,NULL,NULL,NULL,NULL,NULL,NULL,NULL FROM sqlite_master--
```

Le payload fonctionne de la manière suivante :
- `'))` ferme la requête SQL actuelle (fermeture des parenthèses et de la chaîne)
- `UNION SELECT` permet de joindre une seconde requête à la requête originale
- `sql` est la colonne de sqlite_master qui contient les instructions CREATE TABLE de chaque table
- `sqlite_master` est une table spéciale de SQLite qui contient la définition de toutes les tables de la base de données
- `NULL,NULL,NULL,NULL,NULL,NULL,NULL,NULL` complètent les colonnes restantes pour correspondre au nombre de colonnes de la requête originale (9 colonnes au total)
- `--` commente le reste de la requête SQL pour éviter les erreurs de syntaxe

4- Cela va ensuite nous afficher le challenge réussi dans la page du Juice Shop

### Tools used :

- Navigateur web, SQL

## 2) Vulnerabilities :

### Name :

- Injection SQL basée sur UNION (CWE-89)

### Composants affectés :

- Endpoint de recherche produits (/rest/products/search)

- Paramètre de requête q transmis sans validation ni échappement

- Base de données SQLite sous-jacente (table sqlite_master)

### Criticité :

- Critique

## 3) Risques :

Cette vulnérabilité permet à un attaquant non authentifié d'interagir directement avec la base de données via le paramètre q

Les impacts possibles incluent :

- Exfiltration du schéma complet de la base de données (noms des tables, colonnes, types)

- Reconnaissance facilitée pour des attaques SQL plus ciblées (exfiltration de données, modification, suppression)

- Identification de tables sensibles (Users, Cards, Wallets, etc.)

## 4) Actions :

- Utiliser exclusivement des requêtes paramétrées (prepared statements) pour toute interaction avec la base de données

- Mettre en place une validation et un filtrage des entrées côté serveur (longueur, caractères autorisés)

- Activer un WAF (Web Application Firewall) pour détecter et bloquer les patterns d'injection connus
