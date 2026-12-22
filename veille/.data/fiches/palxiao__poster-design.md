---
schema: 1
depot: palxiao/poster-design
source_readme_sha: 2bacc2712428e53d
ecrite_le: 2026-12-22
nature: app
deploiement: autre
prerequis: [Node, clé d'API]
cout: freemium
maturite: utilisable
gouvernance: une personne
alertes: [licence copyleft, mainteneur unique]
verdict: surveiller
---

# palxiao/poster-design

> **Éditeur d'affiches web** auto-hébergeable avec administration et IA, pour équipes produisant des visuels.

## Le problème
Produire des affiches ou des images e-commerce en série avec un outil graphique classique est lent et peu intégrable.

## Ce que ça fait vraiment
Éditeur DOM en Vue 3 (texte, images, SVG, QR, calques), import PSD, détourage dans le navigateur via un modèle ONNX. Serveur Node avec SQLite, export par Puppeteer, génération d'images et de textes via une API compatible OpenAI.

## Comment c'est branché
```mermaid
flowchart TD
  V["src/views"] --> B["designBoard"]
  V --> S["src/store/design"]
  S --> API["src/api/index.ts"]
  API --> R["service/src/control/router.ts"]
  R --> SV["service/src/service"]
  SV --> DB["SQLite"]
  V --> CUT["packages/image-extraction"]
```

## Essayer
```bash
git clone https://github.com/palxiao/poster-design.git
cd poster-design
npm run prepared
npm run serve
```

## Coût et pièges
Compte administrateur par défaut `admin / 123456` à changer. L'IA demande une clé (Zhipu par défaut) ; une offre Plus payante existe pour les entreprises.

## Ce que ce n'est pas
Pas une bibliothèque sous licence permissive : AGPL-3.0, l'ancienne version MIT vit sur une autre branche. Documentation en chinois.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
Surveiller : utile si tu dois générer des visuels à la chaîne avec une API, mais l'AGPL pèse sur toute intégration.

