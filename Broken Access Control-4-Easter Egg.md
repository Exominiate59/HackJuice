# Nested Easter Egg

## 1) Méthodologie :

### Etapes suivies :

1- On trouve un dossier /ftp, dans l'url suivante : https://ctf.juice.cyber.epitest.eu/ftp

![ftp folder](images/ftp_folder.png)

2- Ici, on voit bien qu'il y a un fichier eastere.gg. On essaye de le télécharger mais ça ne fonctionne pas car les fichiers .gg ne sont pas autorisés.

3- On l'ouvre donc avec l'url suivante : https://ctf.juice.cyber.epitest.eu/ftp/eastere.gg%2500.pdf.
Ça convertit le fichier en pdf et ensuite on peut le télécharger.

4- Cela va ensuite nous afficher le challenge réussi dans la page du Juice Shop

### Tools used :

- Web / Ftp

## 2) Vulnerabilities :

### Name :

- Expositions d'informations sensibles

### Composants affectés :

- Répertoire ftp accessible publiquement

- Système de gestions des fichiers

### Criticité :

- Faible

## 3) Risks :

Cette vulnérabilité permet à un attaquant d'accéder à des informations internes de l'applications censé être privées.

Les impacts possiblent incluent :

- Répertoire ftp accessible publiquement

- Exposition de fichiers sensibles

- Fuite de données sensibles

## 4) Actions :

- Restreindre l'accès au répertoire ftp
