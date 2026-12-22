---
schema: 1
depot: mylofi/lofi.so
source_readme_sha: 4ce34ab2f1dd46d4
ecrite_le: 2026-12-22
nature: liste
deploiement: npm
prerequis: [Node, clé d'API]
cout: clé d'API à ta charge
maturite: utilisable
gouvernance: communauté
alertes: [licence non déclarée, matière insuffisante]
verdict: surveiller
---

# mylofi/lofi.so

> **Annuaire de ressources local-first** publié sur lofi.so, pour les développeurs d'applications.

## Le problème
Les ressources sur le logiciel local-first sont dispersées entre articles et bibliothèques.

## Ce que ça fait vraiment
Présente un annuaire, un blog et des pages d'apprentissage en SvelteKit.
Les données viennent de fichiers JSON et Markdown avec recherche intégrée.
Une route de chat appelle Gemini avec un stockage KV, sur Cloudflare.

## Comment c'est branché
```mermaid
flowchart TD
  CJ["content.json"] --> RT["src/routes"]
  RT --> CP["components"]
  CP --> AC["api/chat/+server.ts"]
  AC --> GM["utils/gemini.ts"]
  AC --> KV["server/kv.ts"]
  WR["wrangler.toml"] --> AC
```

## Essayer
```bash
npm install
npm run dev
npm run build
```

## Coût et pièges
Node requis ; le chat suppose une clé Gemini d'après le code. Aucune licence déclarée.

## Ce que ce n'est pas
Ce n'est pas une bibliothèque de synchronisation.
Ce n'est pas un gabarit libre de droits.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À surveiller comme source de veille si tu envisages une application hors ligne ; le code lui-même t'apporte peu.

