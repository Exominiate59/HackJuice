# Email Leak

## 1) Méthodologie :

### Etapes suivies :

1- Aller sur la page de login:

![login page](images/login_page.png)

2- Ouvrez BurpSuite et connectez vous en tant qu'admin par exemple pour intercepter une requête:

![login](images/email_leak_login.png)

3- On reçoit la requête POST de base qui fait qu'on se connecte mais aussi la requête suivante:

![get request](images/email_leak_get_request.png)

4- On a aussi la requête POST qu'on renvoie poir récupérer le token:

![post request token](images/email_leak_post_request.png)

5- On copie le token et on le colle dans la requête GET comme ceci:
```txt
Authorization: Bearer <token>
```
On le rajoute aussi dans les paramètres du cookie comme suivant:
```txt
token=<token>
```
Ça nous renvoie la réponse suivante:

![response request](images/email_leak_get_request_reponse.png)

7- On essaye d'enlever le token d'authorisation et on voit que ça marche encore:

![without token](images/email_leak_without_token.png)

8- Ensuite on va performer une attaque par "callback" comme suivant:

![callback function](images/email_leak_callback_function.png)

9- Pour la faire simple, un "callback" comme ça permet de récupérer le format JSON en sortie d'une fonction.

10- Cela va ensuite nous afficher le challenge réussi dans la page du Juice Shop

### Tools used :

- BurpSuite, Web

## 2) Vulnerabilities :

### Name :

- JSONP injection

### Composants affectés :

- Système d'authentification

### Criticité :

- Élevée

## 3) Risques :

Cette vulnérabilité permet d'accéder à des données sensibles sans authentification.

Les impacts possiblent incluent :

- Fuite d'addresse email

- Violation de la vie privée des utilisateurs

## 4) Actions :

- Vérifier systématiquement l'authentification (par exemple avec l'ajout d'un booléen qui permet de voir ça)
