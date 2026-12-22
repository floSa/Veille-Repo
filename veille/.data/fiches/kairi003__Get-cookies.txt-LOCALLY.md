---
schema: 1
depot: kairi003/Get-cookies.txt-LOCALLY
source_readme_sha: 8c6bf983dd2d95ab
ecrite_le: 2026-12-22
nature: extension
deploiement: rien à installer
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [dernier commit ancien, mainteneur unique]
verdict: surveiller
---

# kairi003/Get-cookies.txt-LOCALLY

> **Extension qui exporte tes cookies** en local au format Netscape ou JSON.

## Le problème
Des outils comme wget ou curl ont besoin de ta session, que le navigateur ne sait pas exporter.

## Ce que ça fait vraiment
Lit les cookies, les formate et les enregistre dans un fichier.
L'auteur indique qu'aucune donnée n'est transmise à l'extérieur.

## Comment c'est branché
```mermaid
flowchart TD
  MAN["manifest.json"] --> POP["popup.mjs"]
  POP --> GET["get_all_cookies.mjs"]
  GET --> FMT["cookie_format.mjs"]
  FMT --> SAVE["save_to_file.mjs"]
  BLD["scripts/build.js"] --> MAN
```

## Essayer
```bash
npm run build:firefox
```
Sous Chrome : charger le dossier `src` en mode développeur, ou passer par le magasin.

## Coût et pièges
Le fichier exporté équivaut à tes identifiants de session : à protéger et ne jamais versionner.

## Ce que ce n'est pas
Ce n'est pas un gestionnaire de mots de passe.
La version du magasin peut être en retard.

## Alternatives
Aucune citée dans le README.

## Pour toi
Utile ponctuellement pour un téléchargement authentifié de données, après lecture du code.

