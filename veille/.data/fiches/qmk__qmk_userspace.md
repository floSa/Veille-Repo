---
schema: 1
depot: qmk/qmk_userspace
source_readme_sha: ba32508548ad87ae
ecrite_le: 2026-12-22
nature: outil
deploiement: compilation
prerequis: [service tiers]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: [licence copyleft]
verdict: ignorer
---

# qmk/qmk_userspace

> **Dépôt modèle pour compiler ses keymaps QMK sans forker le firmware principal.**

## Le problème
Maintenir ses propres dispositions de clavier obligeait à forker le gros dépôt QMK.
Le fork devient lourd à synchroniser.

## Ce que ça fait vraiment
On forke ce modèle et on y range ses keymaps dans `keyboards/`, `layouts/` ou `users/`.
`qmk userspace-add` inscrit les cibles dans `qmk.json`.
La compilation se fait en local ou par GitHub Actions, qui publie le firmware dans les Releases.

## Comment c'est branché
```mermaid
flowchart TD
  K["keyboards/ keymaps"] --> M["Makefile"]
  L["layouts/ keymaps"] --> M
  U["users/ code partagé"] --> M
  J["qmk.json cibles de build"] --> M
  D[".devcontainer/devcontainer.json"] --> S[".devcontainer/setup.sh"]
```

## Essayer
```bash
qmk config user.overlay_dir="$(realpath qmk_userspace)"
qmk new-keymap
qmk userspace-list
qmk userspace-compile
```

## Coût et pièges
Gratuit (GPL-2.0). Il faut d'abord exécuter `qmk setup` ; la compilation en ligne passe par un compte GitHub.
Un nouveau clavier exige toujours de forker le dépôt principal.

## Ce que ce n'est pas
Ce n'est pas le firmware QMK, seulement une couche externe.
Les forks de fabricants non mis à jour ne gèrent pas encore le userspace externe.

## Alternatives
- qmk/qmk_firmware : le dépôt principal, obligatoire pour écrire le firmware d'un nouveau clavier.

## Pour toi
Ignorer, sauf si tu personnalises un clavier QMK : aucun apport pour la donnée ou l'IA.

