---
schema: 1
depot: shirudo-dev/shirudo
source_readme_sha: ec85e6da2a2b8173
ecrite_le: 2026-12-19
nature: outil
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: expérimental
gouvernance: communauté
alertes: []
verdict: ignorer
---

# shirudo-dev/shirudo

> Plateforme Linux qui déploie des micro-correctifs BPF signés et prouve leur état par attestation TPM.

## Le problème
Corriger une faille du noyau ou d'une application sans redémarrer ni mise à jour complète, et pouvoir prouver ce qui tourne sur chaque machine.

## Ce que ça fait vraiment
L'opérateur construit et signe des « upatches » (BPF, Livepatch, correctifs userspace), les pousse sur un registre OCI. Chaque nœud les tire en commande ponctuelle, sans démon. Le noyau vérifie la signature ; un registre TPM par démarrage permet une attestation vérifiable hors ligne. Cibles : x86-64, arm64, riscv64.

## Comment c'est branché
Schéma simplifié d'après la fiche, sans diagramme fourni.
```mermaid
flowchart LR
  A["Opérateur"] --> B["upatch signé"]
  B --> C["Registre OCI"]
  C --> D["Nœud cible : pull"]
  D --> E["Vérif. keyring BPF"]
  D --> F["shirudo attest (TPM)"]
```

## Essayer
Aucune commande documentée dans l'extrait du README : il renvoie à un quickstart en VM locale et à un laboratoire en ligne.

## Coût et pièges
Nécessite un noyau Linux et du matériel compatible (TPM pour l'attestation). La section « Project status » est vide dans le README. 210 issues ouvertes, dépôt créé en octobre 2026.

## Ce que ce n'est pas
Pas un outil de data ou d'IA. C'est une brique de sécurité système, qui verrouille le nœud dès l'initrd.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer pour l'instant : c'est de la sécurité noyau hors de ton périmètre data/MLOps, et le statut du projet n'est pas renseigné.

