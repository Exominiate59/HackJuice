# NOSqL DoS

## 1) Méthodologie :

### Etapes suivies :

1- On voit que l'endpoint vulénrable est le suivant car il est vulnérable aux injections : /rest/products/{id_produit}/reviews

2- Pour faire un DoS il faut faire un sleep en javascript qui permet d'attendre pendant un certain temps comme suivant :
```js
sleep(1000);
```

3- On rentre donc le sleep comme suivant dans l'url suivante :
```txt
https://ctf.juice.cyber.epitest.eu/rest/products/sleep(1000)/reviews
```

4- Cela va ensuite nous afficher le challenge réussi dans la page du Juice Shop

### Tools used :

- Web

## 2) Vulnerabilities :

### Name :

- Inejction SQL menant à un déni de service (CWE-400 / CWE-943)

### Composants affectés :

- Base de données NoSQL

- Application en elle même

### Criticité :

- Critique

## 3) Risques :

Cette vulnérabilité permet à un attaquant de dégrader les performances du serveur de l'application.

Les impacts possiblent incluent :

- Indisponnibilité du service

- Dégradation de l'expérience utilisateur

## 4) Actions :

- Vérifier que le paramètre id est un nombre, par exemple : 
```js
let id = getId();

if (is_number(id) !== 0) {
    id = 0;
    console.log("id is not valid");
}
```
