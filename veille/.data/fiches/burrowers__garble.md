---
schema: 1
depot: burrowers/garble
source_readme_sha: 61a2b3bdd4c4a8ad
ecrite_le: 2026-12-22
nature: outil
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: []
verdict: ignorer
---

# burrowers/garble

> **Obfuscateur de binaires Go** qui enveloppe la chaîne de compilation, pour distribuer un code privé.

## Le problème
Un binaire Go conserve beaucoup d'informations sur le code source : noms, positions, métadonnées de build, même après suppression des symboles.

## Ce que ça fait vraiment
Remplace identifiants, chemins de paquets et positions par des hachages courts, supprime les infos de build et de débogage. `-literals` obfusque les chaînes, `-tiny` retire encore plus (binaire environ 15 % plus petit). Les builds sont reproductibles, et `garble reverse` relit les traces de pile si l'on a les sources.

## Comment c'est branché
```mermaid
flowchart TD
  main["main.go"] --> cache["cache_pkg.go et cache_shared.go"]
  main --> trans["transformer.go"]
  trans --> hash["hash.go"]
  trans --> lit["internal/literals/"]
  trans --> ctrl["internal/ctrlflow/"]
  main --> patcher["internal/patcher/"]
  main --> rev["reverse.go"]
```

## Essayer
```bash
go install mvdan.cc/garble@latest
garble build [build flags] [packages]
garble -h
```

## Coût et pièges
Gratuit. Exige Go 1.27 ou plus et `git` ; un build prend environ deux fois plus de temps. Un `-seed` personnalisé perdu rend `garble reverse` inutilisable.

## Ce que ce n'est pas
Pas une protection absolue : l'obfuscation des littéraux est réversible avec assez d'efforts. Les méthodes exportées ne sont pas obfusquées et les plugins Go ne sont pas pris en charge.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer sauf si tu livres un binaire Go au code privé à un client : le reste d'un profil data / MLOps n'en a pas l'usage.

