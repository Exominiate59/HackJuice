# Premium Paywall

## 1) Méthodologie :

### Etapes suivies :

1- On sait grâce à un autre challenge qu'il existe un endpoint:
```txt
/encryptionkeys
```

2- En y accédant on trouve le fichier:
```txt
premium.key
```

![folder encryptions keys](images/premium_paywall_encryption_folder.png)

3- On regarde le contenu de ce fichier:
```txt
1337133713371337.EA99A61D92D2955B1E9285B55BF2AD42
```

4- Cela ressemble très fortement à une clé pour décrypter un texte.

5- On cherche donc dans le code source du main.js à la recherche d'indice qui pourrait nous aider mais on ne trouve rien

6- Alors on cherche un indice sur internet et on trouve qu'il faut déchiffrer ce texte:
```txt
IvLuRfBJYlmStf9XfL6ckJFngyd9LfV1JaaN/KRTPQPidTuJ7FR+D/nkWJUF+0xUF07CeCeqYfxq+OJVVa0gNbqgYkUNvn//UbE7e95C+6e+7GtdpqJ8mqm4WcPvUGIUxmGLTTAC2+G9UuFCD1DUjg==
```

7- Pour le déchiffrer on essaye de comprendre la clé qu'on a obtenu.
La première partie avant le point est appelé IV, c'est un bloc de données aléattoires fais pour déchiffrer seulement le texte qu'on veut, il est unique. Ensuite, on a la clé qui est la suite.

8- Pour déchiffrer ça on va utiliser openssl, qui, avec certains flags va permettre de déchiffrer cette phrase, voici la commande:
```bash
echo "IvLuRfBJYlmStf9XfL6ckJFngyd9LfV1JaaN/KRTPQPidTuJ7FR+D/nkWJUF+0xUF07CeCeqYfxq+OJVVa0gNbqgYkUNvn//UbE7e95C+6e+7GtdpqJ8mqm4WcPvUGIUxmGLTTAC2+G9UuFCD1DUjg==" | openssl enc -d -aes-256-cbc -K EA99A61D92D2955B1E9285B55BF2AD42 -iv 1337133713371337 -a -A
```

9- Cela nous renvoie le résultat suivant:
```txt
/this/page/is/hidden/behind/an/incredibly/high/paywall/that/could/only/be/unlocked/by/sending/1btc/to/us
```

10- Nous avons plus qu'à nous rendre sur l'url suivante:
```txt
https://ctf.juice.cyber.epitest.eu/this/page/is/hidden/behind/an/incredibly/high/paywall/that/could/only/be/unlocked/by/sending/1btc/to/us
```

11- Cela va ensuite nous afficher le challenge réussi dans la page du Juice Shop

### Tools used :

- Openssl

## 2) Vulnerabilities :

### Name :

- Mauvaise gestion des clés cryptographiques (CWE-321)

### Composants affectés :

- Systèmes de chiffrement

### Criticité :

- Élevée

## 3) Risques :

Cette vulnérabilité permet à un attaquant de contourner les mécanismes de protection des contenus premiums

Les impacts possiblent incluent :

- Exposition de donnée sensible

## 4) Actions :

- Rendre privé l'accès au dossier /encryptionkeys
