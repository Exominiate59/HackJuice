# Access Log

## 1) Méthodologie :

### Etapes suivies :

1- Accéder à la page principale de l'application

2- Souvent on sait que les logs sont accessibles seulement pour les comptes de support.

3- On se doute donc qu'il existe une route accessible avec /support

4- En cherchant des routes accessibles et crédibles pour ce challenge, on trouve une route
```txt
/support/logs
```

![folder access log](images/access_log_folder.png)

5- On télécharge juste les fichiers de logs en cliquant dessus

6- Cela va ensuite nous afficher le challenge réussi dans la page du Juice Shop

### Tools used :

- Web / Énumération manuelle des routes

## 2) Vulnerabilities :

### Name :

- Exposition de fichiers sensibles (CWE-284)

### Composants affectés :

- Système de gestions des logs

### Criticité :

- Moyenne

## 3) Risques :

Cette vulnérabilité permet à un attaquant d'accéder à des informations sensibles via des logs

Les impacts possiblent incluent :

- Fuite d'information sensibles

## 4) Actions :

- Restreindre l'accès à la route /support/logs seulement à l'utilisateur support-team
