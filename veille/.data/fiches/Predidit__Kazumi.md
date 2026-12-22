---
schema: 1
depot: Predidit/Kazumi
source_readme_sha: 2b49561c80e046a2
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: [licence copyleft]
verdict: ignorer
---

# Predidit/Kazumi

> **Lecteur d'anime multiplateforme** en Flutter, qui cherche des sources vidéo avec des règles XPath.

## Le problème
Regarder des séries éparpillées sur plusieurs sites oblige à naviguer entre pages et publicités.

## Ce que ça fait vraiment
Recherche et lecture via des règles personnalisables à base de sélecteurs XPath.
Commentaires défilants, super-résolution Anime4K, téléchargement, DLNA et visionnage à plusieurs.
Métadonnées tirées de l'API Bangumi.

## Comment c'est branché
```mermaid
flowchart TD
  UI["lib/pages"] --> C["Controllers"]
  C --> M["lib/modules"]
  C --> N["lib/request"]
  N --> P["lib/plugins"]
  UI --> B["lib/bbcode"]
```

## Essayer
```bash
[yay/paru] -S kazumi # 从源码构建
[yay/paru] -S kazumi-bin # 二进制包
```

## Coût et pièges
La super-résolution demande un bon GPU et la mise en cache consomme de la mémoire. Les vidéos viennent de sources tierces, avec leurs publicités et des droits à vérifier.

## Ce que ce n'est pas
Pas un service de streaming sous licence. Le README impose de supprimer données et cache sous 24 heures sauf autorisation. Linux est expérimental.

## Alternatives
Aucune nommée dans le README.

## Pour toi
Ignorer : lecteur de loisir au statut juridique incertain, sans apport pour un travail data.

