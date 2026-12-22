---
schema: 1
depot: lyqht/mini-qr
source_readme_sha: 2fccac4e3dc75360
ecrite_le: 2026-12-22
nature: app
deploiement: docker
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence copyleft]
verdict: surveiller
---

# lyqht/mini-qr

> **Application web** pour créer des QR codes stylés et les lire, pour tout public.

## Le problème
Beaucoup de générateurs de QR codes en ligne offrent peu de personnalisation.

## Ce que ça fait vraiment
Couleurs, logo, cadre, niveau de correction, export PNG, JPG, SVG ou texte.
Scan par caméra ou image, export par lot depuis un CSV, modèles pour Wi-Fi, vCard, SEPA et autres.
Installable en PWA, plus de trente langues, auto-hébergeable.

## Comment c'est branché
```mermaid
flowchart TD
  APP["App.vue"] --> CR["QRCodeCreate.vue"]
  APP --> SC["QRCodeScan.vue"]
  CR --> ST["StyledQRCode.vue"]
  ST --> CORE["core.ts"]
  CORE --> MAT["matrix.ts"]
  MAT --> SVG["render/svg.ts"]
  CR --> CSV["csvBatchProcessing.ts"]
```

## Essayer
Aucune commande dans le README ; une démo en ligne existe et SELF_HOSTING.md décrit l'installation Docker.

## Coût et pièges
Gratuit, GPL-3.0 : attention si tu intègres le code dans un produit fermé.

## Ce que ce n'est pas
Pas un service de QR codes dynamiques ni de suivi des scans (non documenté).
La bibliothèque de rendu interne n'est pas présentée comme un paquet à part.

## Alternatives
Aucune nommée dans le README.

## Pour toi
Utile ponctuellement pour générer des QR en lot sans service tiers ; pas un outil data à adopter.

