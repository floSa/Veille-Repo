---
schema: 1
depot: lucaisgrowing/muse-switcher
source_readme_sha: 9f6c5147a1d56c6a
ecrite_le: 2026-12-19
nature: app
deploiement: binaire
prerequis: [compte à créer]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [mainteneur unique]
verdict: ignorer
---

# lucaisgrowing/muse-switcher

> Client natif macOS, Windows et Android pour gérer plusieurs comptes Meta Muse, avec proxys et suivi d'usage.

## Le problème
Muse (muse.ai) n'isole pas plusieurs comptes dans un même navigateur. Changer de compte, de proxy ou de fournisseur de modèle pour Muse Code se fait à la main.

## Ce que ça fait vraiment
Chaque compte vit dans un conteneur WebView séparé (cookies, localStorage, IndexedDB), avec son proxy HTTP ou SOCKS5. Un proxy local (127.0.0.1:18421/v1) bascule le fournisseur de Muse Code sans écrire de clé en clair. L'outil suit le quota et les jetons, propose un chat de groupe multi-comptes et une sauvegarde chiffrée `.musebackup` ou WebDAV.

## Comment c'est branché
Schéma simplifié d'après la fiche, sans diagramme fourni.

```mermaid
flowchart LR
  A[Application native] --> B[Conteneurs par compte]
  A --> C[Proxy local 127.0.0.1:18421]
  C --> D[Fournisseurs OpenAI-compatibles]
  A --> E[Muse Relay PWA mobile]
  A --> F[Sauvegarde .musebackup / WebDAV]
```

## Essayer
```bash
npm install
npm run build:app   # macOS
npm run build:win   # Windows
npm run typecheck
npm test
```

## Coût et pièges
Gratuit, mais il faut un compte Muse. Les binaires ne sont pas signés : Gatekeeper et SmartScreen avertissent au premier lancement. Le build demande Swift 6 (macOS) ou Rust (Windows), absents de la liste des prérequis.

## Ce que ce n'est pas
Ce n'est pas un outil officiel de Meta. Il ne sert qu'à l'écosystème Muse, sans rapport avec le travail data ou MLOps. Le contournement de quotas par rotation de comptes peut contrevenir aux conditions d'usage du service (non documenté dans le README).

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
Ignorer : outil de confort pour un produit grand public (Muse), sans lien avec un travail data / IA / MLOps, par un mainteneur unique.

