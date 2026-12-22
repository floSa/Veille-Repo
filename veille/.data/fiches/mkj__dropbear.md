---
schema: 1
depot: mkj/dropbear
source_readme_sha: 9133dcd5f22bc69b
ecrite_le: 2026-12-22
nature: outil
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: [licence à vérifier, mainteneur unique]
verdict: surveiller
---

# mkj/dropbear

> **Serveur et client SSH** compacts pour systèmes embarqués et environnements contraints.

## Le problème
OpenSSH peut être trop lourd pour un petit équipement ou une image minimale.

## Ce que ça fait vraiment
Fournit un serveur et un client SSH, avec authentification par clé et lecture de `authorized_keys`.
Des outils convertissent les clés OpenSSH et génèrent les clés serveur ; un `scp` peut être compilé.
Il est possible de produire un binaire unique multifonction.

## Comment c'est branché
```mermaid
flowchart TD
  conf["configure.ac et Makefile.in"] --> algo["src/algo.h"]
  agent["src/agentfwd.h"] --> algo
  algo --> ltc["libtomcrypt"]
  ltc --> ltm["libtommath"]
  fuzz["fuzz-harness.c"] --> algo
  tst["test/conftest.py"] --> algo
```

## Essayer
```bash
./dropbearkey -t ed25519 -f dropbear_ed25519_host_key
dropbearconvert openssh dropbear ~/.ssh/id_rsa ~/.ssh/id_rsa.db
dbclient -i ~/.ssh/id_rsa.db <hostname>
```

## Coût et pièges
Gratuit, licence à vérifier. Compilation décrite dans INSTALL.md.
Lancé sans root, le serveur ne gère ni pty ni autres utilisateurs ; les clés hôtes chiffrées ne sont pas prises en charge.

## Ce que ce n'est pas
Pas un remplaçant complet d'OpenSSH.
La documentation est volontairement succincte.

## Alternatives
Aucune nommée comme dépôt ; le README compare seulement le format des clés avec OpenSSH.

## Pour toi
À connaître pour donner un accès SSH à un appareil embarqué ou edge ; sur un serveur classique, garde OpenSSH.

