---
schema: 1
depot: qichiyuhub/rule
source_readme_sha: 282cc958aa08887a
ecrite_le: 2026-12-22
nature: dataset
deploiement: rien à installer
prerequis: [service tiers]
cout: gratuit
maturite: expérimental
gouvernance: une personne
alertes: [licence non déclarée, matière insuffisante]
verdict: ignorer
---

# qichiyuhub/rule

> **Configurations** et règles de routage pour clients proxy, publiées à titre de démonstration vidéo.

## Le problème
Écrire de zéro une configuration de client proxy est long.

## Ce que ça fait vraiment
Propose des profils sing-box, Mihomo et DAE, des listes de routage, et des scripts d'entraînement d'un modèle pour Mihomo.

## Comment c'est branché
Schéma simplifié d'après le diagramme fourni.
```mermaid
flowchart TD
  U["utilisateur"] --> SB["profils sing-box"]
  U --> MH["profils Mihomo"]
  U --> RU["proxy.list et direct.list"]
  T["train_flexible.py"] --> P["go_parser.py"]
  T --> M["modèle entraîné"]
```

## Essayer
Aucune commande documentée.

## Coût et pièges
Licence non déclarée et interdiction de repartage en Chine continentale. L'auteur invite à forker et adapter.

## Ce que ce n'est pas
Ni un logiciel ni des règles universelles ; aucun serveur proxy fourni.

## Alternatives
non documenté

## Pour toi
À ignorer : configurations personnelles sans licence, sans valeur pour un travail data.

