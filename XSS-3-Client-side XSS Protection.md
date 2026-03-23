# Client-side XSS Protection

## 1) Méthodologie :

### Etapes suivies :

1- Aller sur la page de création d'un nouvel utilisateur:

![register page](images/client-site_xss_protection_register_page.png)

2- On ouvre BurpSuite et on complète le formulaire de création de compte:

![registration](images/client-side_xss_protection_form.png)

3- Cela nous donne la requête suivante sur BurpSuite:

![post request](images/client-side_xss_protection_post_requets.png)
![post request parameters](images/client-side_xss_protection_post_request_param.png)

4- Ensuite à la place de l'email on applique la requête xss suivante:
```js
<iframe src="javascript:alert(`xss`)">
```

![response](images/client-side_xss_protection_response.png)

5- Cela va ensuite nous afficher le challenge réussi dans la page du Juice Shop

### Tools used :

- BurpSuite, XSS

## 2) Vulnerabilities :

### Name :

- Injection XSS

### Composants affectés :

- Système de création de compte

### Criticité :

- Élevée

## 3) Risques :

Cette vulnérabilité permet à un attaquant d'injecter du code malveillant.

Les impacts possiblent incluent :

- Éxecution de scripts malveillants

## 4) Actions :

- Valider du côté serveur aussi l'email comme suivant:
```js
const emailRegex = /^[^\s@]+@[^\s@]+\.[^\s@]+$/;

if (!emailRegex.test(email)) {
    return res.status(400).send("invalid email");
}
```
