# Allowlist Bypass

## 1) Méthodologie :

### Etapes suivies :

1- Si on inspecte le code source de l'application dans le main.js, on trouve les routes d'url suivante:
```txt
./redirect?to=https://blockchain.info/address/1AbKfgvw9psQ41NbLi8kufDQTezwG8DRZm
./redirect?to=https://explorer.dash.org/address/Xr556RzuwX6hg5EGpkybbv5RanJoZN17kW
./redirect?to=https://etherscan.io/address/0x0f933ab9fcaaa782d0279c300d73750e1311eae6
```

2- Si nous en testons une ça nous redirige bien vers un autre site:
```txt
https://ctf.juice.cyber.epitest.eu/redirect?to=https://blockchain.info/address/1AbKfgvw9psQ41NbLi8kufDQTezwG8DRZm
```

![blockchain](images/allowlist_bypass_blockchain.png)

3- On se demande donc comment faire ce challenge qui nous dit de rediriger vers une page où on est pas censé être. Après avoir essayer de faire pas mal de chose on tente de mettre un redirect à l'intérieur d'un autre redirect comme suivant:
```txt
https://ctf.juice.cyber.epitest.eu/redirect?to=https://google.com/redirect/?to=https://blockchain.info/address/1AbKfgvw9psQ41NbLi8kufDQTezwG8DRZm
```

4- Ça ne fonctionne pas car google.com ne possède pas de route /redirect. Mais quand on revient sur la page du Juice Shop ça fonctionne bien. Cela a permis d'envoyer une page de redirection de google sur laquelle nosu étions censé être bloqué si on tester juste celle là car seules les urls vu ci-dessus sont normalement autorisées.

![invalid url](images/allowlist_bypass_invalid_url.png)

5- Cela va ensuite nous afficher le challenge réussi dans la page du Juice Shop

### Tools used :

- Web, Code source

## 2) Vulnerabilities :

### Name :

- Contournement d'allowlist via open redirect (CWE-601)

### Composants affectés :

- Système de validation des URLS

### Criticité :

- Moyenne

## 3) Risques :

Cette vulnérabilité permet de rediriger les utilisateurs vers des sites non autorisés

Les impacts possiblent incluent :

- Redirection vers des sites malveillants

## 4) Actions :

- Refuser les redirections imbriquées

- Vérifier l'url complète à chaque fois
