# Poison Null Byte

## 1) Méthodologie :

### Etapes suivies :

1- On trouve un dossier /ftp, dans l'url suivante : https://ctf.juice.cyber.epitest.eu/ftp

![ftp folder](images/ftp_folder.png)

2- Ici, on voit pleins de fichiers, pour ouvrir un fichier on a vu dans un précédent challenge qu'il faut l'ouvrir avec l'url %2500.pdf à la fin de l'url.

3- Le %00 corespond au poison null byte

4- Cela va ensuite nous afficher le challenge réussi dans la page du Juice Shop

### Tools used :

- Web / Ftp

## 2) Vulnerabilities :

### Name :

- Injection de null byte (CWE-158)

### Composants affectés :

- Système de gestions des fichiers (répertoire /ftp)

### Criticité :

- Faible

## 3) Risques :

Cette vulnérabilité permet à un attaquant d'accéder à des informations internes de l'applications censé être privées.

Les impacts possiblent incluent :

- Répertoire ftp accessible publiquement

- Exposition de fichiers sensibles

- Fuite de données sensibles

## 4) Actions :

- Restreindre l'accès au répertoire ftp
