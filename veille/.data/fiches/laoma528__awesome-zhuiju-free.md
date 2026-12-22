---
schema: 1
depot: laoma528/awesome-zhuiju-free
source_readme_sha: d6e5b4c5b086f02c
ecrite_le: 2026-12-22
nature: liste
deploiement: rien à installer
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: []
verdict: ignorer
---

# laoma528/awesome-zhuiju-free

> **Annuaire chinois** de sites et applications de visionnage de séries, avec contrôle de disponibilité.

## Le problème
Les liens vers des sites de vidéo changent ou meurent vite.

## Ce que ça fait vraiment
Les entrées vivent dans `resources.json` avec notes et risques.
GitHub Actions teste chaque jour les pages d'accueil et met à jour le README.
La liste couvre streaming, BT, sous-titres, TVBox et IPTV.

## Comment c'est branché
```mermaid
flowchart TD
  CAT["resources.json"] --> CHK["check-availability.mjs"]
  CHK --> AV["availability.json"]
  CAT --> SYN["sync-readme.mjs"]
  AV --> SYN
  SYN --> RD["README.md"]
  VAL["validate-data.mjs"] --> CAT
```

## Essayer
Aucune commande documentée : consulter les tableaux du README.

## Coût et pièges
Liens probablement contraires au droit d'auteur, publicités, redirections et applications tierces. Publicité de sponsors dans le README.

## Ce que ce n'est pas
Le statut « accessible » ne prouve ni sécurité ni légalité.
Aucun fichier n'est hébergé.

## Alternatives
Aucune alternative nommée pour la liste elle-même.

## Pour toi
Ignorer : contenu à risque juridique et sécuritaire, sans valeur data hormis l'idée d'un contrôle automatique de liens.

