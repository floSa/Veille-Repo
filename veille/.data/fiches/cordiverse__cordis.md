---
schema: 1
depot: cordiverse/cordis
source_readme_sha: 51a639c5e1ebcf55
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: npm
prerequis: [Node]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: [matière insuffisante]
verdict: ignorer
---

# cordiverse/cordis

> **Framework TypeScript de méta-programmation** où tout est plugin sur un contexte commun.

## Le problème
Non documenté dans le README fourni.

## Ce que ça fait vraiment
D'après le code : un paquet core gère contexte, fibres, services et événements.
Un loader et un module hmr rechargent les modules à chaud.
D'autres paquets fournissent http, server, fs et timer.

## Comment c'est branché
```mermaid
flowchart TD
  CX["context.ts"] --> FB["fiber.ts"]
  CX --> SV["service.ts"]
  CX --> EV["events.ts"]
  LD["packages/loader"] --> CX
  HM["packages/hmr"] --> LD
  HT["packages/http"] --> SV
```

## Essayer
Aucune commande documentée : le README ne fait que renvoyer à packages/core/README.md.

## Coût et pièges
Gratuit, licence MIT. Sans documentation à la racine, l'apprentissage passe par le code.

## Ce que ce n'est pas
Pas une application prête à l'emploi. Rien dans la matière fournie ne le lie à l'IA.

## Alternatives
Aucune nommée dans le README.

## Pour toi
Ignorer : architecture à plugins pour applications TypeScript, trop peu documentée pour juger.

