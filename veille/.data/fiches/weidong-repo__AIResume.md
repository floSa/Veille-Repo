---
schema: 1
depot: weidong-repo/AIResume
source_readme_sha: 1854b90328a32487
ecrite_le: 2026-12-22
nature: app
deploiement: npm
prerequis: [Node, clé d'API]
cout: clé d'API à ta charge
maturite: utilisable
gouvernance: une personne
alertes: [licence non déclarée, dernier commit ancien]
verdict: ignorer
---

# weidong-repo/AIResume

> **Éditeur de CV web en chinois avec modèles et aide à la rédaction par IA.**

## Le problème
Mettre en forme un CV et reformuler ses expériences prend du temps.
S'entraîner à les défendre en entretien est difficile seul.

## Ce que ça fait vraiment
Édition avec aperçu en direct, modèles interchangeables et export PDF.
L'IA reformule, approfondit une expérience et simule un entretien.
Les données persistent côté navigateur ; l'API doit être compatible OpenAI, via un proxy Cloudflare.

## Comment c'est branché
```mermaid
flowchart TD
  EDIT["resumeEdit.vue"] --> STORE["useResumeStore.ts"]
  PREV["resumePreview.vue"] --> TPL["src/template"]
  EDIT --> API["src/api/qwenAPI.ts"]
  DEEP["aiDeep/index.vue"] --> API
  API --> WK["aiWorker.ts"]
  WK --> PX["worker.js"]
```

## Essayer
```bash
git clone https://github.com/weidong-repo/AIResume.git
cd AIResume
npm install
npm run dev
```

## Coût et pièges
Node 18 ou plus. La clé et le proxy sont à ta charge, et le contenu du CV part chez le fournisseur du modèle.

## Ce que ce n'est pas
Pas un concepteur visuel en glisser-déposer : c'est encore prévu.
Sans licence déclarée, la réutilisation n'est pas autorisée par défaut.

## Alternatives
Aucune citée dans le README.

## Pour toi
À ignorer : interface en chinois, sans licence et peu active.

