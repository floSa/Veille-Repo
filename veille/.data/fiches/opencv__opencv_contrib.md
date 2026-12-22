---
schema: 1
depot: opencv/opencv_contrib
source_readme_sha: 246c7daab81423c9
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: []
verdict: surveiller
---

# opencv/opencv_contrib

> **Modules supplémentaires d'OpenCV**, pour qui a besoin de fonctions non intégrées à la distribution officielle.

## Le problème
Certains algorithmes de vision sont trop récents ou instables pour entrer dans OpenCV.

## Ce que ça fait vraiment
Chaque module vit dans `modules/` (gapi, ximgproc, xfeatures2d, sfm, cvv) avec son CMakeLists.
On les intègre au build d'OpenCV par `OPENCV_EXTRA_MODULES_PATH`.
Un module devenu mûr et populaire migre vers le dépôt central.

## Comment c'est branché
```mermaid
flowchart TD
  VAR["OPENCV_EXTRA_MODULES_PATH"] --> CM["CMakeLists.txt par module"]
  CM --> GAPI["modules/gapi"]
  CM --> XIMG["modules/ximgproc"]
  CM --> XF["modules/xfeatures2d"]
  CM --> SFM["modules/sfm"]
```

## Essayer
```bash
cmake -DOPENCV_EXTRA_MODULES_PATH=<opencv_contrib>/modules <opencv_source_directory>
make -j5
```

## Coût et pièges
Il faut compiler OpenCV avec les sources des deux dépôts, alignées sur la même branche.
`BUILD_opencv_*` permet d'écarter les modules inutiles.

## Ce que ce n'est pas
Les API ne sont pas stables et les modules sont moins testés.
Ce n'est pas la distribution OpenCV standard.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À surveiller : utile en vision par ordinateur quand une fonction manque à OpenCV, au prix d'un build à maintenir.

