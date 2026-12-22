---
schema: 1
depot: nayuki/QR-Code-generator
source_readme_sha: eea862d8e975c6df
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: [licence non déclarée, mainteneur unique]
verdict: surveiller
---

# nayuki/QR-Code-generator

> **Bibliothèque de génération de QR codes** en six langages, au code court et commenté.

## Le problème
Les générateurs de QR codes sont souvent opaques ou limités sur les options d'encodage.

## Ce que ça fait vraiment
Même API en Java, TypeScript/JavaScript, Python, Rust, C++ et C.
Gère les 40 versions et les 4 niveaux de correction.
Sort la matrice brute des modules ; le dessin reste à ta charge.
Kanji et segmentation optimale en Java seulement.

## Comment c'est branché
```mermaid
flowchart TD
  SEG["QrSegment.java"] --> QR["QrCode.java"]
  C["c/qrcodegen.c"] --> CPP["cpp/qrcodegen.cpp"]
  CPP --> DEMO["QrCodeGeneratorDemo.cpp"]
  PY["python/qrcodegen.py"]
  TS["qrcodegen.ts"] --> TSD["qrcodegen-output-demo.ts"]
  RS["rust/src/lib.rs"]
```

## Essayer
Aucune commande documentée dans le README : il montre un exemple en Java et renvoie à la page du projet.

## Coût et pièges
Gratuit. Le README reproduit le texte de la licence MIT, mais le catalogue n'en détecte aucune : à vérifier dans les fichiers avant réutilisation.

## Ce que ce n'est pas
Ce n'est ni un lecteur de QR codes ni un générateur d'images PNG ou SVG prêtes à l'emploi.

## Alternatives
Aucune nommée dans le README.

## Pour toi
Surveiller : le fichier Python unique dépanne pour encoder sans dépendance, mais il faut écrire le rendu.

