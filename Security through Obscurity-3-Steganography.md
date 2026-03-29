# Steganography

## 1) Méthodologie :

### Etapes suivies :

1- Aller sur la page "About Us" (`/#/about`) et regarder le carrousel de photos des customer feedbacks.

2- En cherchant les irrégularités parmi les fichiers images, on remarque que `5.png` est le seul fichier PNG parmi des JPGs dans le carrousel. C'est le suspect.

![carousel](images/carousel.png)

3- On télécharger l'image directement

4- Les outils de stéganographie en ligne (stylesuxx, mobilefish, incoherency) ne donnent rien d'utile. L'outil qu'il faut utiliser est **OpenStego** (https://github.com/syvaidya/openstego/releases).

5- Ouvrir l'image `5.png` avec la fonction "Extract Data" dans OpenStego (aucun mot de passe nécessaire).

6- L'image extraite révèle un personnage. On identifie le personnage caché : **Pickle Rick**

![pickle rick](images/pickle_rick.png)

7- Le challenge dit "Rat out via /#/contact" — donc on va sur la page **Contact**, on écrit le nom exact du personnage dans le champ commentaire et on soumet.

8- Cela va ensuite nous afficher le challenge réussi dans la page du Juice Shop

### Tools used :

- Navigateur web, OpenStego, OSINT

## 2) Vulnerabilities :

### Name :

- Security through Obscurity / Stéganographie (CWE-656)

### Composants affectés :

- Images du carrousel sur la page About Us

- Données cachées dans des fichiers images accessibles publiquement

### Criticité :

- Faible

## 3) Risques :

Cette vulnérabilité repose sur la dissimulation de données à l'intérieur de fichiers images publiquement accessibles

Les impacts possibles incluent :

- Exfiltration de données cachées dans des images sans détection

- Canal de communication clandestin via des fichiers publics

## 4) Actions :

- Scanner les fichiers uploadés pour détecter du contenu stéganographique

- Ne pas se reposer sur l'obscurcissement pour protéger des informations sensibles
