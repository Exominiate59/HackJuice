# Blockchain Hype

## 1) Méthodologie :

### Etapes suivies :

1- Dans le répertoire /ftp on retrouve un fichier encrypt.pyc

![ftp répertoire](images/ftp_folder.png)

2- On télécharge ce fichier avec l'url suivante qui va permettre de l'ouvrir avec les bons droits car on ne peut pas ouvrir les fichiers comme ça. Voici l'url:
```txt
https://ctf.juice.cyber.epitest.eu/ftp/encrypt.pyc%2500.pdf
```

3- Les fichiers .pyc sont des fichiers python. On utilise donc un outil appeler "uncompyle6" qui va nous permettre de décompiler ce fichier python.
```bash
uncompyle6 encrypt.pyc > encrypt.py
```

4- Dans le fichier encrypt.py on obtient ça:

```python
confidential_document = open('announcement_encrypted.md', 'r')
N = 145906768007583323230186939349070635292401872375357164399581871019873438799005358938369571402670149802121818086292467422828157022922076746906543401224889672472407926969987100581290103199317858753663710862357656510507883714297115637342788911463535102712032765166518411726859837988672111837205085526346618740053
e = 65537
encrypted_document = open('announcement.md', 'w')
for char in confidential_document.read():
    encrypted_document.write(str(pow(ord(char), e, N)) + '\n')

encrypted_document.close()
```

5- Nous voyons deux choses importante, la première les deux clés "N" et "e", et la deuxième que ce script utilise le fichier announcement_encrypted.md qui se trouve aussi dans le répertoire /ftp.

6- On récupère donc aussi le fichier announcement_encrypted.md avec l'url suivante :
```txt
https://ctf.juice.cyber.epitest.eu/ftp/announcement_encrypted.md
```

7- Ensuite, nous allons donc créer un petit script python qui permet de décrypter le fichier announcement_ecnrypted.md: 
```python
N = 145906768007583323230186939349070635292401872375357164399581871019873438799005358938369571402670149802121818086292467422828157022922076746906543401224889672472407926969987100581290103199317858753663710862357656510507883714297115637342788911463535102712032765166518411726859837988672111837205085526346618740053
e = 65537

lookup = {}
for i in range(32, 127):
    encrypted = pow(i, e, N)
    lookup[encrypted] = chr(i)

with open('announcement_encrypt.md', 'r') as f:
    lines = f.read().splitlines()

result = ''
for line in lines:
    if line.strip():
        result += lookup.get(int(line.strip()), '?')

print(result)
```

8- Ça va ensuite nous donner le résultat suivant : 
```txt
Major Announcement:??Token Sale - Initial Coin Offering??Lorem ipsum dolor sit amet, consetetur sadipscing elitr, sed diam nonumy eirmod tempor invidunt ut labore et dolore magna aliquyam erat, sed diam voluptua. At vero eos et accusam et justo duo dolores et ea rebum. Stet clita kasd gubergren, no sea takimata sanctus est Lorem ipsum dolor sit amet. Lorem ipsum dolor sit amet, consetetur sadipscing elitr, sed diam nonumy eirmod tempor invidunt ut labore et dolore magna aliquyam erat, sed diam voluptua. At vero eos et accusam et justo duo dolores et ea rebum. Stet clita kasd gubergren, no sea takimata sanctus est Lorem ipsum dolor sit amet. Lorem ipsum dolor sit amet, consetetur sadipscing elitr, sed diam nonumy eirmod tempor invidunt ut labore et dolore magna aliquyam erat, sed diam voluptua. At vero eos et accusam et justo duo dolores et ea rebum. Stet clita kasd gubergren, no sea takimata sanctus est Lorem ipsum dolor sit amet. Give us all your money. Duis autem vel eum iriure dolor in hendrerit in vulputate velit esse molestie consequat, vel illum dolore eu feugiat nulla facilisis at vero eros et accumsan et iusto odio dignissim qui blandit praes??URL: /#/tokensale-ico-ea
```

9- Il nous reste plus qu'à aller à l'url suivante comme vu dans le texte:
```txt
https://ctf.juice.cyber.epitest.eu/#/tokensale-ico-ea
```

10- Cela va ensuite nous afficher le challenge réussi dans la page du Juice Shop

### Tools used :

- Python / FTP / uncompyle6

## 2) Vulnerabilities :

### Name :

- Mauvaise implémentation cryptographique + Exposition de code sensible (CWE-327 / CWE-522)

### Composants affectés :

- Répertoire /ftp

- Système de chiffrement

### Criticité :

- Moyenne

## 3) Risques :

Cette vulnérabilité permet à un attaquant d'accéder à des informations censées être protégées.

Les impacts possiblent incluent :

- Déchiffrement de données sensibles

- Fuite d'informations sensibles

## 4) Actions :

- Restreindre l'accès au répertoire /ftp aux administrateurs

- Ne jamais exposer de fichier .pyc compiler dans un répertoire public
