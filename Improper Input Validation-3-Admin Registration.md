# Admin Registration

## 1) Méthodologie :

### Etapes suivies :

1- Nous allons sur la page de login et plus précisemment sur celle qui permet de créer un nouvel utilisateur

![register page](images/admin_registration_register.png)

2- Quand on est dessus on lance notre outil préférer BurpSuite pour intercepter la requête quand on crée un nouvel utilisateur. On rentre ensuite toutes les informations de notre nouvel utilisateur:

![complete form register](images/admin_registration_complete_form.png)

3- On clique sur le bouton "Register" qui va nous envoyer une requête dans BurpSuite:

![post request](images/admin_registration_post_request.png)
![post request](images/admin_registration_post_request_param.png)

4- Si nous renvoyons la requête nous voyons bien qu'il y a un champ dans la réponse appelé role qui est à customer de base. L'objectif est de le modifier pour que le nouvel utilisateur soit un role "admin".

![validation request](images/admin_registration_request_validation.png)

5- On voit bien qu'on est devenu comme rôle admin ici, tout a bien fonctionné.

6- Cela va ensuite nous afficher le challenge réussi dans la page du Juice Shop

### Tools used :

- BurpSuite

## 2) Vulnerabilities :

### Name :

- Elevation de privilèges

### Composants affectés :

- Gestion des rôles et des privilèges

- Système d'inscriptions des utilisateurs

### Criticité :

- Critique

## 3) Risques :

Cette vulnérabilité permet à un attaquant d'obtenir des privilèges administrateur sans autorisation

Les impacts possiblent incluent :

- Accès aux fonctionnalités d'administrateur

- Accès aux informations utilisateurs

## 4) Actions :

- Vérifier qu'on est jamais plus d'une personne qui a le rôle admin sur l'application pour éviter ce genre de chose, par exemple :
```js
const nbAdmin = getNbAdmin(users);
const newUser;
// users est la table de tous les users

if (nbAdmin === 1) {
    newUser.role = "customer";
}
```
