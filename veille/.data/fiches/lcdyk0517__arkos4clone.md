---
schema: 1
depot: lcdyk0517/arkos4clone
source_readme_sha: 9526c96e3e9f4a92
ecrite_le: 2026-12-22
nature: outil
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: [matière insuffisante]
verdict: ignorer
---

# lcdyk0517/arkos4clone

> **Images ArkOS adaptées aux consoles portables RK3326 non prises en charge.**

## Le problème
Les consoles clones à puce RK3326 ne démarrent pas correctement avec les images ArkOS d'origine.

## Ce que ça fait vraiment
Des scripts combinent une image ArkOS ou dArkOS avec noyaux, DTB, micrologiciels et émulateurs modifiés.
`dtb_selector` copie ensuite sur la carte SD la configuration propre à l'appareil.
GitHub Actions construit et publie les images.

## Comment c'est branché
```mermaid
flowchart TD
  CI["GitHub Actions"] --> BI["build_image.sh"]
  BI --> MA["mount_arkos.sh"]
  BI --> RF["replace_file"]
  BI --> CS["consoles - boot.ini et DTB"]
  SEL["dtb_selector.go"] --> CS
  BI --> UB["uboot"]
```

## Essayer
Aucune commande documentée dans le README fourni.

## Coût et pièges
Gratuit. Un DTB mal choisi change la façon dont le noyau voit la carte. Le dépôt embarque des binaires et micrologiciels.

## Ce que ce n'est pas
Ce n'est pas un système d'exploitation écrit de zéro mais une surcouche d'ArkOS. Le README fourni ne nomme guère que les contributeurs ; la description vient du code.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
Ignorer, car c'est du bricolage de consoles de jeu sans usage professionnel pour toi.

