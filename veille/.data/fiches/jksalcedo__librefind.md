---
schema: 1
depot: jksalcedo/librefind
source_readme_sha: 4c5f07e025ef58bd
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence copyleft, dépend d'un SaaS]
verdict: ignorer
---

# jksalcedo/librefind

> **Application Android qui repère les logiciels propriétaires installés et propose des équivalents libres.**

## Le problème
Se passer de Google oblige à inventorier ses applications et à chercher une à une des remplaçantes libres.

## Ce que ça fait vraiment
Analyse localement les paquets installés et calcule un score de souveraineté.
Interroge une base communautaire Supabase pour proposer des alternatives libres.
Permet de soumettre et de vérifier des fiches, avec points et badges.

## Comment c'est branché
```mermaid
flowchart TD
  a1["app/src"] --> s2["supabase/functions"]
  s1["supabase/migrations"] --> s2
  c3["sync-dev.yml"] --> c2["scripts/sync-fdroid.mjs"]
  c2 --> c1["scripts/export-catalog.mjs"]
  c1 --> s1
  b1["app/build.gradle.kts"] --> a1
```

## Essayer
Aucune commande documentée : installer l'application depuis F-Droid.

## Coût et pièges
Gratuit. Demande la permission `QUERY_ALL_PACKAGES` et un accès réseau vers Supabase.

## Ce que ce n'est pas
Ce n'est pas un outil de désinstallation ni une analyse entièrement hors ligne. Le README annonce qu'elle ne fonctionnera plus sur les appareils Android certifiés après 2026/2027.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
Ignorer, car c'est une aide à la vie privée sur téléphone, sans apport pour la data ou l'IA.

