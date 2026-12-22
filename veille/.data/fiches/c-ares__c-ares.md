---
schema: 1
depot: c-ares/c-ares
source_readme_sha: 5e4386282c3af6fe
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: []
verdict: ignorer
---

# c-ares/c-ares

> **Résolveur DNS asynchrone en C**, pour les applications réseau à requêtes parallèles.

## Le problème
La résolution DNS du système bloque et se prête mal aux requêtes parallèles.

## Ce que ça fait vraiment
Envoie des requêtes DNS non bloquantes, plusieurs en parallèle.
Gère boucle d'événements par système, cache et configuration locale.
Compile en C89 sur de nombreux systèmes ; fuzzé par OSS Fuzz et livré avec des signatures.

## Comment c'est branché
```mermaid
flowchart TD
  AR["include/ares.h"] --> QU["ares_query.c"]
  QU --> SN["ares_send.c"]
  SN --> CN["ares_conn.c"]
  CN --> PA["ares_dns_parse.c"]
  SN --> QC["ares_qcache.c"]
  SC["ares_sysconfig.c"] --> QU
```

## Essayer
```bash
gpg -v --verify c-ares-1.29.0.tar.gz.asc c-ares-1.29.0.tar.gz
```
La construction est décrite dans INSTALL.md.

## Coût et pièges
Gratuit, MIT. Importer les clés des mainteneurs avant de vérifier les archives.

## Ce que ce n'est pas
Pas un serveur DNS ni un résolveur récursif complet : un résolveur client.
Pas une bibliothèque Python.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer sauf si vous écrivez du code réseau en C : c'est une brique basse que vos outils embarquent déjà sans que vous ayez à la toucher.

