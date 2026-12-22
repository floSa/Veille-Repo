---
schema: 1
depot: chef/bento
source_readme_sha: 7919a16c75af7b40
ecrite_le: 2026-12-22
nature: outil
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: []
verdict: ignorer
---

# chef/bento

> **Modèles Packer** pour construire des boîtes Vagrant, destinés aux équipes d'infrastructure et de tests.

## Le problème
Fabriquer des images de machines virtuelles reproductibles pour plusieurs systèmes et hyperviseurs est laborieux.

## Ce que ça fait vraiment
Fournit des modèles Packer et un CLI Ruby `bento`.
Commandes `build`, `list`, `test` (test-kitchen) et `upload` vers Vagrant Cloud.
Vise VirtualBox, VMware, Parallels, UTM, qemu et Hyper-V ; les deux derniers sont expérimentaux.
Une partie des boîtes est publiée sous l'organisation bento.

## Comment c'est branché
```mermaid
flowchart TD
  BIN["bin/bento"] --> CLI["lib/bento/cli.rb"]
  CLI --> RUN["lib/bento/runner.rb"]
  RUN --> PE["lib/bento/packerexec.rb"]
  PE --> VARS["os_pkrvars"]
  PE --> BLD["pkr-builder.pkr.hcl"]
  BLD --> SCR["packer_templates/scripts"]
```

## Essayer
```bash
vagrant box add bento/ubuntu-18.04
bento build os_pkrvars/debian/debian-13-x86_64.pkrvars.hcl
bento list
bento test
```

## Coût et pièges
Requiert Packer 1.7+, Vagrant 2.4+, un hyperviseur et Ruby pour le CLI.
Les systèmes propriétaires (RHEL, SUSE) demandent de fournir soi-même les ISO.

## Ce que ce n'est pas
Pas un outil de conteneurs ni d'images cloud.
Toutes les boîtes des fournisseurs expérimentaux n'existent pas sur Vagrant Cloud.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer : le MLOps passe surtout par des conteneurs ; utile uniquement si tu dois tester sur de vraies machines virtuelles.

