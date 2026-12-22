---
schema: 1
depot: DefinitelyTyped/DefinitelyTyped
source_readme_sha: 0e8b5e031cb492f8
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: npm
prerequis: [Node]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [licence à vérifier]
verdict: ignorer
---

# DefinitelyTyped/DefinitelyTyped

> **Le dépôt communautaire des définitions de types TypeScript pour les paquets npm.**

## Le problème
Beaucoup de bibliothèques JavaScript n'embarquent pas de types.
Sans eux, l'éditeur et le compilateur ne détectent pas les erreurs d'appel.

## Ce que ça fait vraiment
Chaque paquet `@types/nom` contient des fichiers de déclaration pour une bibliothèque.
On l'installe et le compilateur l'inclut.
Les contributeurs modifient ou créent des paquets, testés par type-check, puis revus avec l'aide d'un bot.

## Comment c'est branché
```mermaid
flowchart TD
  C["Contributeur"] --> PR["Pull request"]
  PR --> T["types/"]
  T --> NPM["registre npm"]
  U["Utilisateur TypeScript"] --> NPM
  NPM --> TSC["Compilateur TypeScript"]
```

## Essayer
```bash
npm install --save-dev @types/node
pnpm install
```

## Coût et pièges
Gratuit. Le dépôt est très gros : un clone sans blobs est conseillé pour contribuer.
Les types décrivent une API sans garantir qu'ils correspondent à l'exécution.

## Ce que ce n'est pas
Ce n'est pas une bibliothèque de code exécutable.
Une bibliothèque écrite en TypeScript doit embarquer ses propres types plutôt que venir ici.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer comme sujet de veille : tu consommes ces paquets automatiquement si tu écris du TypeScript, sans avoir à suivre le dépôt.

