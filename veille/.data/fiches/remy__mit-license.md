---
schema: 1
depot: remy/mit-license
source_readme_sha: 9c6f0d426e6769d3
ecrite_le: 2026-12-22
nature: service
deploiement: SaaS
prerequis: [compte à créer]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: [licence à vérifier]
verdict: ignorer
---

# remy/mit-license

> Service qui héberge une page de licence MIT personnelle par sous-domaine.

## Le problème
Recopier le texte MIT et tenir l'année à jour dans chaque projet est répétitif.
Un lien stable évite cette maintenance.

## Ce que ça fait vraiment
Un fichier JSON dans users/ (au minimum `copyright`) crée ton sous-domaine sur mit-license.org.
La page se rend en HTML ou en texte, avec thème CSS au choix et gravatar optionnel.
L'URL permet de fixer les années et de choisir MIT ou ISC.

## Comment c'est branché
```mermaid
flowchart TD
  SRV["server.js"] --> GET["routes/get.js"]
  SRV --> POST["routes/post.js"]
  GET --> LOAD["lib/load-user.js"]
  LOAD --> USERS["users/*.json"]
  POST --> USERS
  GET --> MIT["licenses/MIT.ejs"]
```

## Essayer
Aucune commande documentée : on crée un fichier `nom.json` dans users/ et on propose une pull request.
```bash
# contenu du fichier : {"copyright": "Nom, https://exemple.com"}
```

## Coût et pièges
Gratuit, hébergé sur Heroku et financé par des dons.
Le nom et, si tu le mets, l'email deviennent publics.

## Ce que ce n'est pas
Pas un outil de conformité ni d'audit de licences.
Le lien ne remplace pas le fichier LICENSE attendu dans un dépôt.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer pour un travail data ou MLOps : un fichier LICENSE dans le dépôt fait le travail sans dépendre d'un service tiers.

