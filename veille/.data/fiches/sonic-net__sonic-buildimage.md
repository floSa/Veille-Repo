---
schema: 1
depot: sonic-net/sonic-buildimage
source_readme_sha: 0c06bcc079373463
ecrite_le: 2026-12-22
nature: outil
deploiement: compilation
prerequis: [Docker, beaucoup de RAM]
cout: gratuit
maturite: éprouvé
gouvernance: fondation
alertes: [licence à vérifier]
verdict: ignorer
---

# sonic-net/sonic-buildimage

> Construit les images du système réseau SONiC pour commutateurs, par famille d'ASIC.

## Le problème
Un système réseau ouvert pour commutateurs doit être assemblé pour chaque puce, avec ses pilotes et services.

## Ce que ça fait vraiment
Le Makefile produit un installateur ONIE ou Aboot et les images Docker des services (base clé-valeur, routage, état du commutateur), pour Broadcom, Mellanox, Marvell, commutateur virtuel et d'autres. Une SBOM est disponible en option.

## Comment c'est branché
```mermaid
flowchart TD
  RT["SONiC Runtime"] --> HM["health_checker/manager.py"]
  HM --> SVC["service_checker.py"]
  HM --> BASE["health_checker.py"]
  PLAT["sonic_platform/common.py"] --> DEV["device_info.py"]
  TH["thermal_manager.py"] --> PLAT
  BGP["managers_allow_list.py"] --> RT
```

## Essayer
```bash
git clone --recurse-submodules https://github.com/sonic-net/sonic-buildimage.git
sudo modprobe overlay
cd sonic-buildimage
make configure PLATFORM=[ASIC_VENDOR]
make SONIC_BUILD_JOBS=4 all
```

## Coût et pièges
Environ 300 Go de disque, KVM, et à peu près 28 Go de RAM pour quatre tâches ; la construction dure des heures. Ne pas lancer `make` en root.

## Ce que ce n'est pas
Ce n'est pas un logiciel pour serveur ordinaire : il faut un commutateur compatible ou la plateforme virtuelle.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer, sauf rôle réseau de centre de calcul : coût de construction élevé sans usage en data.

