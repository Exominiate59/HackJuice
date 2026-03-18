# Misplaced Signature File

## 1) Méthodologie :

### Etapes suivies :

1- On trouve un dossier /ftp, dans l'url suivante : https://ctf.juice.cyber.epitest.eu/ftp

![ftp folder](images/ftp_folder.png)

2- Ici, on voit pleins de fichiers, on voit le fichier coupons_2013.md.bak.

3- On essaye de l'ouvrir mais on ne peut pas alors on utilise le Poison Null Byte trouvé plus tôt dans un autre challenge, voici l'url utilisé :
```txt
https://ctf.juice.cyber.epitest.eu/ftp/suspicious_errors.yml%2500.md
```

4- Cela va ensuite nous afficher le challenge réussi dans la page du Juice Shop

### Tools used :

- Web / Ftp

## 2) Vulnerabilities :

### Name :

- Coutournement de restriction (CWE-158)

### Composants affectés :

- Système de gestions des fichiers (répertoire /ftp)

### Criticité :

- Moyenne

## 3) Risques :

Cette vulnérabilité permet à un attaquant de télécharger des fichiers contenant potentiellement des données sensibles.

Les impacts possiblent incluent :

- Répertoire ftp accessible publiquement

- Fuite de données sensibles

## 4) Actions :

- Restreindre l'accès au répertoire ftp, le rendre privé.
