---
schema: 1
depot: digint/btrbk
source_readme_sha: 9f5e3878795429ff
ecrite_le: 2026-12-22
nature: outil
deploiement: rien à installer
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: [licence copyleft, mainteneur unique]
verdict: surveiller
---

# digint/btrbk

> **Sauvegarde de sous-volumes btrfs** par snapshots incrémentaux, pour administrateurs Linux.

## Le problème
Sauvegarder souvent de gros volumes par copie de fichiers est lent et incohérent.

## Ce que ça fait vraiment
Crée des snapshots atomiques et les transfère de façon incrémentale, en local ou par SSH.
Politiques de rétention, plusieurs cibles, reprise après interruption.
Cibles brutes chiffrées vers un stockage non btrfs, en mode expérimental.

## Comment c'est branché
```mermaid
flowchart TD
  A["btrbk.conf"] --> C["btrbk Perl"]
  F["btrbk.timer"] --> G["btrbk.service"]
  G --> C
  C --> E["ssh_filter_btrbk.sh"]
  C --> I["kdf_pbkdf2.py"]
```

## Essayer
```bash
wget https://raw.githubusercontent.com/digint/btrbk/master/btrbk
chmod +x btrbk
sudo ./btrbk ls /
btrbk -c /path/to/myconfig -v -n run
```

## Coût et pièges
btrfs-progs 4.12 ou plus, Perl ; accès root nécessaire. Restreindre la clé SSH sans mot de passe.

## Ce que ce n'est pas
Ne restaure pas : la restauration est manuelle.
Les snapshots locaux seuls ne protègent pas d'une panne disque.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À envisager si vos machines d'entraînement sont en btrfs : protège datasets et expériences à faible coût ; testez une restauration.

