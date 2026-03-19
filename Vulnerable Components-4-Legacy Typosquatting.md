# Legacy Typosquatting

## 1) Méthodologie :

### Etapes suivies :

1- Accéder au répertoire /ftp:

```txt
https://ctf.juice.cyber.epitest.eu/ftp
```

![ftp folder](images/ftp_folder.png)

2- On télécharge le fichier package.json.bak qui contient toutes les dépendances de l'application

```txt
https://ctf.juice.cyber.epitest.eu/ftp/package.json.bak%2500.pdf
```

3- Dans ce fichier on y retrouve toutes les dépendances. On connait un site npm qui permet de voir un readme de chaque package:

```txt
https://www.npmjs.com/
```

4- Quand on rentre une extension à un moment ça nous donne ça:

![epilogue js](images/legacy_typosquatting_epilogue.png)

5- On voit que c'est bien epilogue-js qui est la dépendance ciblé, pour envoyer cette dépendance au shop on doit l'envoyer en commentaire comme ceci:

![validation epilogue](images/legacy_typosquatting_validation.png)

6- Cela va ensuite nous afficher le challenge réussi dans la page du Juice Shop

### Tools used :

- NPM / FTP

## 2) Vulnerabilities :

### Name :

- Dépendance vulnérable via typosquatting (CWE-1104)

### Composants affectés :

- Gestion des dépendances

### Criticité :

- Moyenne

## 3) Risques :

Cette vulnérabilité peut compromettre toute l'application via cette dépendance

Les impacts possiblent incluent :

- Compromission de l'application

## 4) Actions :

- Mettre à jour la dépendances vers sa version la plus récente
