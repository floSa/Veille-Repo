---
schema: 1
depot: kholia/OSX-KVM
source_readme_sha: 050cfff098a24439
ecrite_le: 2026-12-22
nature: doc
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence non déclarée, mainteneur unique]
verdict: ignorer
---

# kholia/OSX-KVM

> **Scripts et notes** pour faire tourner macOS en machine virtuelle QEMU/KVM sous Linux.

## Le problème
Compiler ou tester sur macOS sans matériel Apple est difficile à mettre en place.

## Ce que ça fait vraiment
`fetch-macOS-v2.py` télécharge l'installeur, `OpenCore-Boot.sh` démarre la VM avec le chargeur OpenCore.
Des variantes couvrent le mode sans écran, libvirt et le passthrough matériel.
Versions proposées de High Sierra à Tahoe.

## Comment c'est branché
```mermaid
flowchart TD
  F["fetch-macOS-v2.py"] --> B["OpenCore-Boot.sh"]
  K["kvm.conf"] --> B
  C["OpenCore/config.plist"] --> E["OpenCore.efi"]
  X["Kexts"] --> E
  B --> E
  B --> H["boot-macOS-headless.sh"]
  B --> L["macOS-libvirt-Catalina.xml"]
```

## Essayer
```bash
git clone --depth 1 --recursive https://github.com/kholia/OSX-KVM.git
./fetch-macOS-v2.py
qemu-img create -f qcow2 mac_hdd_ng.img 256G
./OpenCore-Boot.sh
```

## Coût et pièges
CPU VT-x ou SVM, AVX2 depuis Ventura, QEMU 8.2.2 ou plus, disque rapide.
Pas d'accélération graphique ni de son fiable. La conformité à l'EULA d'Apple est à évaluer soi-même.

## Ce que ce n'est pas
Pas un remplacement d'un Mac physique.
Le support commercial et le dépôt privé sont réservés aux sponsors.

## Alternatives
non documenté

## Pour toi
À ignorer : utile pour tester du logiciel macOS, mais sans accélération GPU et juridiquement incertain pour un usage pro data.

