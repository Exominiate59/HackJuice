# Upload Size

## 1) Méthodologie :

### Etapes suivies :

1- Aller sur la page complaint

![complaint page](images/complaint_page.png)

2- Ouvrir BurpSuite pour intercepter la requête POST

![post request](images/post_request_upload_type.png)

3- Une fois la requête interceptée, changer le paramètre "filename" de la requête pour le remplacer par un fichier volontairement plus grand que 100 kB. On doit pour cela aussi remplacer le contenu binaire du fichier (en dessous du paramètre "Content-Type" vu sur l'image) pour le rempalcer par le contenu binaire du nouveau fichier

![change request](images/change_request_upload_type.png)

4- Appuyez ensuite sur le bouton "Send" qui va renvoyer la requête

5- Une fois cette action effectuée, fermer le repeater dans BurpSuite

6- Cela va ensuite nous afficher le challenge réussi dans la page du Juice Shop

### Tools used :

- BurpSuite

## 2) Vulnerabilities :

### Name :

- Téléversement de fichier non restreint (Unrestricted File Upload - CWE-434)

### Composants affectés :

- Système de stockage des fichiers côté serveur

- Fonctionnalités d'upload de fichiers

### Criticité :

- Moyenne

## 3) Risques :

Cette vulnérabilité peut permettre à un attaquant de téléverser des fichiers trop volumineux.

- Saturation de l'espace de stockage du serveur

- Risque de DoS (Déni de service)

- Dégradation des performances de l'application

## 4) Actions :

- Mettre en place une validation plus stricte des tailles des fichiers
