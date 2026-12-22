---
schema: 1
depot: pop-os/iso
source_readme_sha: 604165ceb3cb771f
ecrite_le: 2026-12-22
nature: outil
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: [licence à vérifier]
verdict: ignorer
---

# pop-os/iso

> Outils de construction des images ISO de la distribution Pop!_OS.

## Le problème
Produire une image d'installation reproductible implique amorçage, paquets, chargeur et signature.

## Ce que ça fait vraiment
Un Makefile amorce un Ubuntu puis le configure dans un chroot.
Germinate sélectionne les paquets, puis l'ISO est assemblée avec GRUB et le shim EFI.
QEMU permet de la tester en BIOS ou UEFI.

## Comment c'est branché
```mermaid
flowchart TD
  MK["Makefile"] --> UBU["mk/ubuntu.mk"]
  UBU --> CHR["mk/chroot.mk"]
  CHR --> SCH["scripts/chroot.sh"]
  CHR --> GER["mk/germinate.mk"]
  GER --> ISO["mk/iso.mk"]
  ISO --> QEM["mk/qemu.mk"]
```

## Essayer
```bash
gpg --recv-keys 204DD8AEC33A7AFF
./deps.sh
make
make qemu_uefi
```

## Coût et pièges
Au moins 40 Gio libres ; il faut générer et publier sa propre clé GPG.

## Ce que ce n'est pas
Ce n'est pas un outil générique de création de distributions, et le README cite encore la version 17.10.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer : construction d'ISO système, sans lien avec le MLOps sauf besoin d'images sur mesure.

