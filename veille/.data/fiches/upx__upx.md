---
schema: 1
depot: upx/upx
source_readme_sha: 23954720e37619e8
ecrite_le: 2026-12-22
nature: outil
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [licence à vérifier]
verdict: ignorer
---

# upx/upx

> **Compresseur d'exécutables** pour réduire la taille des programmes et bibliothèques à distribuer.

## Le problème
De gros binaires coûtent en disque, en téléchargement et en temps de chargement réseau.

## Ce que ça fait vraiment
Compresse les exécutables, typiquement de 50 à 70 %, pour plusieurs formats dont Windows et Linux.
Le fichier obtenu reste autonome : un stub le décompresse au lancement.
Il sait aussi décompresser, tester et lister les fichiers traités.

## Comment c'est branché
```mermaid
flowchart TD
  CM["CMakeLists.txt"] --> UT["src/util"]
  FL["src/filter"] --> CP["src/compress"]
  UT --> CP
  CP --> ST["src/stub"]
  CO["src/console"] --> UT
  TS["misc/testsuite"] --> CM
```

## Essayer
```bash
upx program.exe
upx --best program.exe
upx --brute program.exe
upx --help
```

## Coût et pièges
Gratuit, GPL avec exceptions pour les binaires compressés. UPX hérite du contexte de sécurité : ne traiter que des fichiers de confiance. Certains antivirus se méfient des binaires empaquetés.

## Ce que ce n'est pas
Ni protection ni chiffrement : les auteurs refusent d'en ajouter.
Ne réduit pas la mémoire utilisée par un programme.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer pour la data et le MLOps, car le poids de tes livrables vient surtout des images et des modèles, que UPX ne traite pas utilement.

