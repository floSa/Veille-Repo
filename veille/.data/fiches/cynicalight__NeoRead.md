---
schema: 1
depot: cynicalight/NeoRead
source_readme_sha: 7b8838513639f572
ecrite_le: 2026-12-19
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence non déclarée, mainteneur unique]
verdict: surveiller
---

# cynicalight/NeoRead

> Lecteur EPUB et PDF local pour livres et articles scientifiques, avec traduction bilingue et assistant IA qui cite ses sources.

## Le problème
Les outils de lecture se réduisent souvent à « envoyer un fichier, obtenir un résumé » : mise en page, annotations et repérage précis y passent à la trappe.

## Ce que ça fait vraiment
Gère une bibliothèque de livres et de documents, avec annotations, notes Markdown et export. Les PDF sont analysés localement (OCR, formules en LaTeX, références). Vues original, parallèle, reflow et traduction. Un assistant IA répond avec des renvois cliquables au texte et peut chercher dans toute la bibliothèque. Mode Work avec dossier local, compétences et MCP.

## Comment c'est branché
```mermaid
flowchart LR
  A[apps/desktop Electron] --> B[apps/web React]
  A --> C[apps/server Go + CLI neoread]
  C --> D[(SQLite + fichiers originaux)]
  C --> E[apps/processor PDF / OCR]
  C --> F[apps/agent]
  F --> G[Modèle de l'utilisateur]
```

## Essayer
```bash
git clone https://github.com/cynicalight/NeoRead.git
cd NeoRead
pnpm install
pnpm desktop
```

## Coût et pièges
Node 22+, pnpm 10.30.3 et Go 1.26.5+ pour compiler. Premier build : téléchargement d'environ 67 Mo de modèle de mise en page. Traduction et assistant demandent ton propre compte ou ta clé d'API, à ta charge. Aucune licence déclarée : réutilisation du code incertaine.

## Ce que ce n'est pas
Pas un outil de résumé automatique. Ne gère ni PDF protégés par mot de passe, ni EPUB à DRM, ni mise en page verticale. Les installeurs sont présentés comme un miroir de « NeoRead Pro ».

## Alternatives
- Zotero : comparé pour la vitesse de rendu des PDF dans le README.

## Pour toi
À surveiller : lecture de papiers avec assistant sourcé et données locales, utile à un profil data ; l'absence de licence et le mainteneur unique restent des freins.

