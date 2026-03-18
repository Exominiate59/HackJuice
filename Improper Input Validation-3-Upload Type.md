# Upload Type

## 1) Méthodologie :

### Etapes suivies :

1- Aller sur la page complaint

![complaint page](images/complaint_page.png)

2- Ouvrir BurpSuite pour intercepter la requête POST

![post request](images/post_request_upload_type.png)

3- Une fois la requête interceptée, changer les paramètres "filename" et "Content-Type" de la requête pour mettre un fichier qui est ni un .pdf et ni un .zip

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

- Élevé

## 3) Risques :

Cette vulnérabilité peut permettre à un attaquant de téléverser des fichiers malveillants sur le serveur. Cela peut impacter plusieurs impacts de sécurité.

- Exécution de code malveillants sur le serveur, RCE (Remote Code Execution)

- Distribution de logiciels malveillant aux utilisateurs

- Fuite ou modification de données sensibles

- Accès non autorisé aux fichiers du serveur

## 4) Actions :

- Mettre en place une validation stricte des extensions de fichiers autorisées (pdf et zip)

- Stocker les fichiers téléversés dans un répertoire non executable
