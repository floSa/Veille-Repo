---
schema: 1
depot: cisco/openh264
source_readme_sha: af1e190473efb146
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: []
verdict: ignorer
---

# cisco/openh264

> **Codec H.264** d'encodage et de décodage en C++, pour les applications temps réel comme WebRTC.

## Le problème
Encoder et décoder du H.264 en temps réel demande un codec optimisé et portable.
Sans bibliothèque prête, l'intégration vidéo est hors de portée.

## Ce que ça fait vraiment
Encode et décode le profil Constrained Baseline jusqu'au niveau 5.2, en YUV 4:2:0 et flux Annex B.
Gère contrôle de débit, simulcast, couches temporelles et changements dynamiques de résolution.
Optimisations assembleur x86 et ARM, repli en C/C++ ailleurs.

## Comment c'est branché
```mermaid
flowchart TD
  CE["welsenc.cpp"] --> AP["codec_api.h"]
  AP --> EE["welsEncoderExt.cpp"]
  AP --> DX["welsDecoderExt.cpp"]
  EE --> EX["encoder_ext.cpp"]
  DX --> DC["decoder_core.cpp"]
  EX --> CM["codec/common/src/mc.cpp"]
  DC --> CM
```

## Essayer
```bash
meson setup builddir
ninja -C builddir
meson test -C builddir -v
```

## Coût et pièges
Gratuit, licence BSD ; NASM 2.10.06 ou plus est requis pour l'assembleur.
Problèmes connus au-delà de 3840x2160 et pour des images compressées de plus de 1 Mo au décodage.

## Ce que ce n'est pas
Pas un codec H.264 complet : profil Constrained Baseline seulement, sans AVX.
Pas un outil vidéo en ligne de commande prêt à l'emploi, les exécutables servent de démonstration.

## Alternatives
non documenté dans le README.

## Pour toi
À ignorer pour un profil data ou IA : brique vidéo bas niveau, pertinente seulement si tu construis un flux temps réel.

