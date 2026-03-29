# Privacy Policy Inspection

## 1) Méthodologie :

### Etapes suivies :

1- Aller sur la page de la privacy policy :
```txt
/#/privacy-security/privacy-policy
```

2- En passant la souris lentement sur chaque paragraphe du texte, certains mots s'enflamment (effet CSS caché "fire/hot").

3- Ouvrir l'inspecteur HTML (F12 → Elements) et chercher tous les éléments avec la classe `hot` :
```html
<span class="hot">...</span>
```

4- On note tous les textes dans ces balises `<span class="hot">` :
- `http://localhost`
- `We may also`
- `instruct you`
- `to refuse all`
- `reasonably necessary`
- `responsibility`

5- En combinant ces fragments, on forme l'URL :
```txt
/we/may/also/instruct/you/to/refuse/all/reasonably/necessary/responsibility
```

6- On visite cette URL sur l'instance Juice Shop :
```txt
https://ctf.juice.cyber.epitest.eu/we/may/also/instruct/you/to/refuse/all/reasonably/necessary/responsibility
```

7- On reçoit une 404 (fichier thank-you.jpg introuvable), mais le challenge se valide quand même dans la page du Juice Shop

### Tools used :

- Navigateur web, Inspecteur HTML (F12)

## 2) Vulnerabilities :

### Name :

- Security through Obscurity (CWE-656)

### Composants affectés :

- Page de politique de confidentialité (Privacy Policy)

- Endpoints cachés accessibles via des indices dissimulés dans le CSS

### Criticité :

- Faible

## 3) Risques :

Cette vulnérabilité repose sur la dissimulation d'informations sensibles dans le code source de la page plutôt que sur un véritable contrôle d'accès

Les impacts possibles incluent :

- Découverte d'endpoints cachés par inspection du code source

- Accès à des ressources non référencées mais accessibles publiquement

## 4) Actions :

- Ne pas se reposer sur l'obscurcissement pour protéger des ressources sensibles

- Mettre en place de véritables contrôles d'accès côté serveur pour les endpoints sensibles
