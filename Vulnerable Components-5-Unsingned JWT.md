# Unsigned JWT

## 1) Méthodologie :

### Etapes suivies :

1- Aller sur la page de connexion:

![register page](images/unsigned_jwt_login_page.png)

2- On ouvre ensuite BurpSuite et on clique sur "Log in". Onr ecoit deux requêtes, une requête GET:

![get request](images/unsigned_jwt_get_request.png)

et une requête POST:

![post request](images/unsigned_jwt_post_request.png)

3- On renvoie la requête POST et on voit que je récupère un token:

![recup token](images/unsigned_jwt_token_recup.png)

4- Sur le site token.dev on peut rentrer ce token pour voir quelles sont les données dans ce token:

![token.dev](images/unsigned_jwt_tokendev.png)

5- On change l'email pour que le token soit équivalent:

![change token](images/unsigned_jwt_change_mail.png)

6- On rajoute le token forgé grâce à token.dev dans la requête GET. On le rajotue à la fois dans le "Cookie" et dans le "Authorization Bearer"

![ajout du token](images/unsigned_jwt_get_request_validation.png)

7- Cela va ensuite nous afficher le challenge réussi dans la page du Juice Shop

### Tools used :

- BurpSuite, token.dev

## 2) Vulnerabilities :

### Name :

- Token JWT non signé

### Composants affectés :

- Système d'authentification

### Criticité :

- Élevée

## 3) Risques :

Cette vulnérabilité permet à un attaquant de compromettre entièrement le système d'authentification.

Les impacts possiblent incluent :

- Usurpation d'identité

- Accès non autorisé aux données

## 4) Actions :

- Toujours vérifier que le token est bien signé
```js
const jwt = require('jsonwebtoken');
const SECRET = process.env.JWT_SECRET;

function verifyToken(token) {
    try {
        const decoded = jwt.verify(token, SECRET);
        return decoded;
    } catch (err) {
        throw new Error("Token invalide");
    }
}
```
