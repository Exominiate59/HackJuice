# XXE Data Access

## 1) Méthodologie :

### Etapes suivies :

1- Le but de ce challenge est d'obtenir le contenu du fichier /etc/passwd via injection xml

2- Tout d'abord pour trouver où envoyer notre fichier xml c'est assez simple il faut trouver le seul endroit où l'on peut envoyer un fichier qui est l'endpoint:
```txt
/complaint
```

3- Aller sur la page de complaint. Comme sur certains autres challenges, il faut envoyer un fichier soit pdf soit zip qu'on va modifier ensuite.

4- Pour cela, ouvrez BurpSuite. Rentrez un fichier pdf par exemple:

![validation valid file](images/xxe_data_access_valid_file.png)

5- Ensuite, dans BurpSuite on obtient la requête suivante:

![post request](images/xxe_data_access_post_request.png)
![post request](images/xxe_data_access_post_request_param.png)

6- Créez un fichier appeler par exemple xxe.xml avec ce contenu:
```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE foo [
  <!ELEMENT foo ANY >
  <!ENTITY xxe SYSTEM "file:///etc/passwd" >
]>
<trades>
  <metadata>
    <n>Apple Juice</n>
    <trader>
      <foo>&xxe;</foo>
      <n>B. Kimminich</n>
    </trader>
    <units>1500</units>
    <price>106</price>
  </metadata>
</trades>
```

7- Ensuite, envoyez le dans la requête sur BurpSuite comme ceci:

![change request](images/xxe_data_access_change_request.png)

8- Envoyez la requête et vous allez obtenir le résultat suivant:

![response from request](images/xxe_data_access_response.png)

9- Cela va ensuite nous afficher le challenge réussi dans la page du Juice Shop

### Tools used :

- XML

## 2) Vulnerabilities :

### Name :

- Injection XML

### Composants affectés :

- Système de complaint des clients

### Criticité :

- Élevée

## 3) Risques :

Cette vulnérabilité permet à un attaquant de récupérer le contenu de fichier stocké sur le serveur

Les impacts possiblent incluent :

- Perte de confiance des clients

- Déni de service (arrêt du serveur)

## 4) Actions :

- Rajouter ça dans la ligne du parseur xml dans le code:
```js
const file = libxmljs.parseXml(xmlData, { noent: false, noblanks: true });
```
Le "noent" nous prive de faire ENTITY dans le fichier xml.
