---
schema: 1
depot: ajeetdsouza/zoxide
source_readme_sha: 396400a355f3c6f1
ecrite_le: 2026-12-22
nature: outil
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: []
verdict: adopter
---

# ajeetdsouza/zoxide

> **Commande `cd` intelligente** qui retient les dossiers fréquents, pour les habitués du terminal.

## Le problème
Retaper de longs chemins vers les mêmes projets fait perdre du temps à chaque fois.

## Ce que ça fait vraiment
Enregistre les dossiers visités et les classe par fréquence et récence.
`z mot` saute au meilleur candidat, `zi` propose un choix via fzf.
Importe l'historique d'autres outils (autojump, z, atuin).
Fonctionne avec les principaux shells.

## Comment c'est branché
```mermaid
flowchart TD
  SH["shell utilisateur"] --> ADD["cmd/add.rs"]
  SH --> Q["cmd/query.rs"]
  ADD --> DB["db/mod.rs"]
  Q --> DB
  INIT["cmd/init.rs"] --> R["shell.rs"]
  R --> SH
  SH --> F["fzf"]
```

## Essayer
```bash
curl -sSfL https://raw.githubusercontent.com/ajeetdsouza/zoxide/main/install.sh | sh
eval "$(zoxide init bash)"
z foo
```

## Coût et pièges
Il faut ajouter la ligne d'initialisation au fichier du shell. Les paquets Debian et Ubuntu sont en retard ; fzf 0.51 minimum pour la sélection interactive.

## Ce que ce n'est pas
Pas un moteur de recherche : il ne connaît que les dossiers déjà visités. Lire un script avant de l'exécuter par `curl | sh`.

## Alternatives
- autojump : cité comme inspiration, importable.
- z : l'approche d'origine, en script shell.

## Pour toi
À adopter : gain quotidien immédiat pour circuler entre dépôts et dossiers d'expériences.

