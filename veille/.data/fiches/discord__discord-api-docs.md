---
schema: 1
depot: discord/discord-api-docs
source_readme_sha: 629081d4fa77acbb
ecrite_le: 2026-12-22
nature: doc
deploiement: rien à installer
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: [licence copyleft, matière insuffisante]
verdict: ignorer
---

# discord/discord-api-docs

> **Sources de la documentation développeur de Discord**, publiée avec Mintlify.

## Le problème
Écrire un bot sans référence à jour de l'API mène à des erreurs.

## Ce que ça fait vraiment
D'après le code : pages MDX sur les ressources, événements, interactions et Social SDK.
`docs.json` pilote le site.
Des outils vérifient le build et génèrent les références du SDK avec doxygen.

## Comment c'est branché
```mermaid
flowchart TD
  CFG["docs.json"] --> RES["developers/resources"]
  CFG --> EV["developers/events"]
  CFG --> INT["developers/interactions"]
  SDK["discord-social-sdk"] --> DOX["tools/doxygen"]
  CHK["checkBuild.ts"] --> CFG
```

## Essayer
```bash
npm i -g mintlify
mintlify dev
```

## Coût et pièges
Gratuit, sous CC-BY-SA-4.0 (partage à l'identique). Aperçu local sur le port 3000.

## Ce que ce n'est pas
Ce n'est ni l'API ni une bibliothèque cliente.
Le README ne couvre que l'aperçu local et l'entraide.

## Alternatives
Aucune nommée dans le README.

## Pour toi
Ignorer : lis le site si tu fais un bot d'alerte, le dépôt ne sert qu'à contribuer.

