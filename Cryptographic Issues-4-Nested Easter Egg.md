# Nested Easter Egg

## 1) Méthodologie :

### Etapes suivies :

1- On trouve un dossier /ftp, dans l'url suivante : https://ctf.juice.cyber.epitest.eu/ftp

![ftp folder](images/ftp_folder.png)

2- Ici, on voit bien qu'il y a un fichier eastere.gg. On essaye de le télécharger mais ça ne fonctionne pas car les fichiers .gg ne sont pas autorisés. On l'ouvre donc avec l'url suivante : https://ctf.juice.cyber.epitest.eu/ftp/eastere.gg%2500.pdf.
Ça convertit le fichier en pdf et ensuite on peut le télécharger.

3- Après avoir télécharger le fichier on le "cat" pour récupérer son contenu et on obtient ça :

![contenu fichier easter egg](images/contenu_fichier_easter_egg.png)

4- On obtient une phrase en base64 qu'on décode en faisant la commande suivante : 
```bash
echo "<phrase>" | base64 -d
```

5- On obtient donc la phrase suivante : 
```txt
/gur/qrif/ner/fb/shaal/gurl/uvq/na/rnfgre/rtt/jvguva/gur/rnfgre/rtt
```

6- On voit que cette phrase est du ROT13 c'est à dire que ça a été changé de sens de 13 caractères (exemple: A devient N). En appliquant un petit script python comme suivant on trouve la vraie url : 
```python
import codecs
text = codecs.decode("/gur/qrif/ner/fb/shaal/gurl/uvq/na/rnfgre/rtt/jvguva/gur/rnfgre/rtt", 'rot_13')
print(text)
```
```bash
/the/devs/are/so/funny/they/hid/an/easter/egg/within/the/easter/egg
```

7- On rentre l'url suivante : https://ctf.juice.cyber.epitest.eu/the/devs/are/so/funny/they/hid/an/easter/egg/within/the/easter/egg

8- Cela va ensuite nous afficher le challenge réussi dans la page du Juice Shop

### Tools used :

- Script Python

## 2) Vulnerabilities :

### Name :

- Expositions d'informations sensibles

### Composants affectés :

- Répertoire ftp accessible publiquement

- Système de gestions des fichiers

### Criticité :

- Faible

## 3) Risques :

Cette vulnérabilité permet à un attaquant d'accéder à des informations internes de l'applications censé être privées.

Les impacts possiblent incluent :

- Répertoire ftp accessible publiquement

- Exposition de fichiers sensibles

- Fuite de données sensibles

## 4) Actions :

- Restreindre l'accès au répertoire ftp
