# Vulnerable Library

## 1) Méthodologie :

### Etapes suivies :

1- Nous savons qu'il existe un répertoire /ftp, on décide donc d'y aller avec l'url suivante : https://ctf.juice.cyber.epitest.eu/ftp

![customer feedback](images/ftp_folder.png)

2- Nous trouvons ici le fichier package.json.bak. On le récupère ensuite comme ceci : https://ctf.juice.cyber.epitest.eu/ftp/package.json.bak%2500.md
Ceci nous télécharge directement le fichier en lui même

3- Quand on "cat" le fichier pour regarder son contenu on retrouve toutes les dépendances de l'application

4- On retrouve une dépendance qui est la suivante :
```bash
"express-jwt": "0.1.3"
```
Cette librairie est vulnérable à la CVE-2020-15084 qui inclut les versions inférieurs ou égales à express-jwt 5.3.3.

5- Pour valider ce challenge on doit envoyer un commentaire sur la page du customer feedback: 

![customer feedback library](images/vulnerable_library_validation.png)

6- Cela va ensuite nous afficher le challenge réussi dans la page du Juice Shop

### Tools used :

- Web, Npm

## 2) Vulnerabilities :

### Name :

- Utilisations de composants vulnérables (CWE-1104)

### Composants affectés :

- Bibliothèques JavaScript

### Criticité :

- Élevée

## 3) Risques :

Cette vulnérabilité permet à un attaquant d'exploiter des failles connues de la bibliothèque utilisée.

Les impacts possiblent incluent :

- Possiblité de forger ses propres jetons

- Contournement de l'authentification

## 4) Actions :

- Mettre à jour la dépendance ciblé
