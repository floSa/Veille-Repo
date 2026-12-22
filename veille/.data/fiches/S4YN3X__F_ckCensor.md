---
schema: 1
depot: S4YN3X/F_ckCensor
source_readme_sha: ad2228c6a7594fcb
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [compte à créer]
cout: freemium
maturite: utilisable
gouvernance: une personne
alertes: [mainteneur unique, dépend d'un SaaS]
verdict: ignorer
---

# S4YN3X/F_ckCensor

> **Modificateur du client** Yandex Music qui remplace les titres censurés ou retirés, en russe.

## Le problème
Des morceaux sont bipés ou retirés du catalogue Yandex Music.

## Ce que ça fait vraiment
Injecte un script dans le client et substitue audio, titres et pochettes à partir de listes distantes mises à jour toutes les dix minutes.
Permet de déposer ses propres fichiers et de créer des playlists non censurées.
Une application en zone de notification active le correctif et tient l'historique.

## Comment c'est branché
```mermaid
flowchart TD
  M["main.go"] --> A["app.go"]
  A --> R["remote.go listes"]
  A --> P["asarpatch.go"]
  P --> L["launch.go"]
  A --> T["tray.go"]
  A --> S["store.go"]
```

## Essayer
Aucune commande dans le README. L'installation suit un guide par plateforme.

## Coût et pièges
Abonnement Yandex Plus requis. Modifier le client peut enfreindre les conditions du service, et une mise à jour peut casser le correctif. Questions de droits sur les titres restaurés.

## Ce que ce n'est pas
Pas un moyen d'écouter sans abonnement. Pas de version Linux ni iOS. Présenté par l'auteur comme éducatif, à tes risques.

## Alternatives
- FckCensor de Hazzz895 : base de remplacements et idée d'origine.

## Pour toi
Ignorer : propre à un service russe, avec un risque sur le compte et aucun apport métier.

