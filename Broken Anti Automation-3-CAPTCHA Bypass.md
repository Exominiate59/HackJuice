# CAPTCHA Bypass

## 1) Méthodologie :

### Etapes suivies :

1- Aller sur la page des customer feedback

![customer feedback](images/customer_feedback.png)

2- Ici, on rentre un commentaire, un rating et le résultat du captcha et on clique sur le bouton "Submit"

![customer feedback](images/validation_customer_feedback.png)

3- On intercepte la requête POST qui nous renvoie ceci:

![request post](images/captcha_bypass_request_post.png)
![request post](images/captcha_bypass_request_post_param.png)

4- Ensuite, sans modifier la requête on envoie 10 fois d'affilée la requête.

5- Cela va ensuite nous afficher le challenge réussi dans la page du Juice Shop

### Tools used :

- BurpSuite

## 2) Vulnerabilities :

### Name :

- Coutournement de CAPTCHA

### Composants affectés :

- Mécanisme de validation de CAPTCHA

- Formulaire de customer feedback

### Criticité :

- Moyenne

## 3) Risques :

Cette vulnérabilité permet à un attaquant d'automatiser l'envoie de requêtes sans être bloqués par le CAPTCHA.

Les impacts possiblent incluent :

- Spam massif de formulaires

- Pollution de données

## 4) Actions :

- Limiter un nombre de 3 commentaire toutes les 5 minutes pour éviter le spam massif et le bypass de CAPTCHA
