---
schema: 1
depot: storytold/pdfcraft
source_readme_sha: e43c3e869465dc45
ecrite_le: 2026-12-19
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: expérimental
gouvernance: entreprise
alertes: []
verdict: surveiller
---

# storytold/pdfcraft

> Lecteur et éditeur PDF natif écrit en Rust, pour lire, organiser, fusionner et protéger des PDF hors ligne.

## Le problème
Les outils PDF complets sont souvent payants, en ligne ou fermés, et peu pilotables par script.

## Ce que ça fait vraiment
Rendu fidèle (typographie, CJK, transparence), recherche, organisation des pages, fusion et découpe, commentaires, formulaires, calques, chiffrement jusqu'à AES-256, OCR avec écran de vérification. Tout passe par une table d'outils JSON accessible via CLI, serveur MCP opt-in ou API Rust. Le README se dit en alpha, environ 55 % prêt pour l'usage courant.

## Comment c'est branché
```mermaid
flowchart TD
  UI["pdfcraft-ui-egui"] --> EN["pdfcraft-engine"]
  AU["pdfcraft-automation : CLI et MCP"] --> EN
  EN --> OR["pdfcraft-organize"]
  EN --> RN["pdfcraft-render"]
  EN --> CO["pdfcraft-cos"]
  CO --> CR["pdfcraft-crypt et pdfcraft-filters"]
```

## Essayer
```bash
pdfcraft-cli combine report.pdf appendix.pdf --out combined.pdf
pdfcraft-cli extract report.pdf --pages 1,3,5-8 --out highlights.pdf
pdfcraft-cli text paper.pdf --page 3
```

## Coût et pièges
Gratuit, sans compte ni télémétrie. Compiler demande Rust 1.95+. Le serveur MCP est opt-in et sans port réseau. Le README fourni est tronqué dans la section Downloads.

## Ce que ce n'est pas
Pas un convertisseur de documents Office (absent) ni un éditeur fiable de texte existant. Le rendu s'appuie encore sur la crate `hayro`, d'où « emprunté ».

## Alternatives
Le README cite qpdf et poppler comme références de vérification, pas comme alternatives.

## Pour toi
Surveiller : l'extraction de texte et le MCP aident à nourrir des pipelines de documents, mais l'outil est jeune.

