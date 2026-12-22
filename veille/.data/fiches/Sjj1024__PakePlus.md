---
schema: 1
depot: Sjj1024/PakePlus
source_readme_sha: 4644bda09fd4f3f8
ecrite_le: 2026-12-22
nature: outil
deploiement: binaire
prerequis: [compte à créer]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [mainteneur unique, dépend d'un SaaS]
verdict: surveiller
---

# Sjj1024/PakePlus

> **Emballeur de pages web** en applications de bureau et mobiles, sur base Tauri.

## Le problème
Transformer un site ou un build Vue ou React en application demande un environnement natif complet.

## Ce que ça fait vraiment
Il charge une page dans une fenêtre Tauri et y injecte du JavaScript personnalisé.
La compilation passe par GitHub Actions avec un jeton, ou en local.
Il accepte aussi un dossier `dist` statique et expose des API système.

## Comment c'est branché
```mermaid
flowchart TD
  TC["tauri.conf.json"] --> LB["src-tauri/src/lib.rs"]
  CJ["custom.js"] --> LB
  LB --> CM["command/cmds.rs"]
  SC["scripts/ppconfig.json"] --> TC
  FL["fastlane/Fastfile"] --> SC
```

## Essayer
```bash
pnpm i
pnpm run dev
pnpm run build
```

## Coût et pièges
Le jeton GitHub demande des droits larges et le dépôt de build est public.
Applications non signées sur macOS : il faut lever la quarantaine à la main.

## Ce que ce n'est pas
Le code front-end n'est plus publié en source ouverte.
Le README réserve l'empaquetage à un usage personnel, et ajoute une étoile au projet en votre nom.

## Alternatives
Aucun dépôt alternatif nommé dans le README.

## Pour toi
Surveiller : commode pour emballer une démo web, mais les droits du jeton et le code non publié freinent l'adoption.

