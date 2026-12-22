---
schema: 1
depot: Nutlope/logocreator
source_readme_sha: 952920c20b917323
ecrite_le: 2026-12-22
nature: app
deploiement: npm
prerequis: [clé d'API, Node]
cout: clé d'API à ta charge
maturite: utilisable
gouvernance: une personne
alertes: [licence non déclarée, dépend d'un SaaS, mainteneur unique]
verdict: ignorer
---

# Nutlope/logocreator

> **Générateur web de logos par modèle d'image, avec export d'un kit de marque.**

## Le problème
Obtenir un logo et ses déclinaisons sans graphiste est long.
Les services en ligne imposent souvent un compte.

## Ce que ça fait vraiment
Génère des logos avec FLUX.2 pro sur Together AI, les retouche avec FLUX.1 Kontext.
Exporte en SVG et PNG, accepte un logo de référence et affiche le coût approximatif.
Application Next.js ; authentification Clerk et limitation Upstash optionnelles.

## Comment c'est branché
```mermaid
flowchart TD
  CMP["app/components"] --> API["app/api"]
  CMP --> HK["use-brand-kit.ts"]
  HK --> LIB["app/lib"]
  API --> LIB
  PRX["proxy.ts"] --> API
  ENV[".env.example"] --> API
```

## Essayer
```bash
git clone https://github.com/Nutlope/logocreator
pnpm install
pnpm dev
```

## Coût et pièges
Clé Together AI obligatoire (`TOGETHER_API_KEY`), chaque génération est facturée.
Aucune licence : réutiliser le code n'est pas autorisé par défaut.

## Ce que ce n'est pas
Pas un modèle local : tout part chez Together.
Aucune garantie d'originalité du logo pour un dépôt de marque.

## Alternatives
Aucune citée dans le README.

## Pour toi
À ignorer comme brique technique : simple habillage d'une API d'images, sans licence.

