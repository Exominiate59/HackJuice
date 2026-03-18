# Login Amy

## 1) Méthodologie :

### Etapes suivies :

1- Accéder à la page de connexion de l'application

![login page](images/login_page.png)

2- On rentre l'email de amy qui est la suivante:
```txt
amy@juice-sh.op
```

3- Pour trouver son mot de passe on va devoir faire de l'OSINT c'est à dire rechercher son mot de passe à l'aide d'indice grâce à internet.

4- On trouve que amy est un personnage dans Futurama (série télévisée américaine). Il y a un autre personnage connu qui s'appelle "Kif" qui est le mari de Amy.

5- Dans l'indice du challenge on nous dit que ça prend 93 trillions d'années à brute-force. Grâce à ce site https://www.grc.com/haystack.htm, on peut voir que ça nous donne le temps de brute-force ce mot de passe.

6- On teste quelque chose pour voir si ça peut fonctionner en mettant Kif. Ça nous dit que ça prend seulement 2.39 minutes à cracker. En mettant pleins de points on ne tombe jamais précisement sur la valeur donnée dans l'indice

7- Alors on test avec K1f peut être que ça aurait plus de succès, des fois certaines lettres sont changés en chiffres pour que ça plus sécurisés. On trouve le bon résultat avec cette combinaison et des points ensuite:

![login amy](images/login_amy_password_brute-force.png)

8- Cela va ensuite nous afficher le challenge réussi dans la page du Juice Shop

### Tools used :

- Web / OSINT

## 2) Vulnerabilities :

### Name :

- Utilisation d'informations publiques pour deviner un mot de passe (CWE-521)

### Composants affectés :

- Système d'authentification

### Criticité :

- Moyenne

## 3) Risques :

Cette vulnérabilité permet à un attaquant de se connecter en tant qu'un autre utilisateur sans y être autorisé.

Les impacts possiblent incluent :

- Accès à des données personnelles

- Compromission de la confidentialité

## 4) Actions :

- Activer une authentification à double facteur (Microsoft Authentificator)
