---
schema: 1
depot: jd-opensource/micro-app
source_readme_sha: 7f6a86fe4587b99b
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: npm
prerequis: [Node]
cout: gratuit
maturite: utilisable
gouvernance: entreprise
alertes: []
verdict: ignorer
---

# jd-opensource/micro-app

> **Framework micro-frontend** de JD qui intègre des applications web comme des composants.

## Le problème
Réunir plusieurs applications front indépendantes dans une même page provoque des conflits de JavaScript et de styles.

## Ce que ça fait vraiment
Un élément `<micro-app>` charge la sous-application depuis son URL. Bac à sable JavaScript, isolation des styles et des éléments, préchargement, complétion des adresses de ressources, greffons et communication. Indépendant du framework front.

## Comment c'est branché
```mermaid
flowchart TD
  IDX["src/index.ts"] --> CRE["src/create_app.ts"]
  CRE --> MGR["src/app_manager.ts"]
  CRE --> SRC["src/source"]
  CRE --> SBX["src/sandbox"]
  CRE --> INT["src/interact"]
```

## Essayer
```bash
yarn add @micro-zoe/micro-app
```
Puis appeler `microApp.start()` à l'entrée de l'application.

## Coût et pièges
Gratuit. Les sous-applications doivent autoriser le CORS. Proxy est indispensable : pas d'IE. CustomElements peut demander un polyfill.

## Ce que ce n'est pas
Ce n'est pas un système de build ni une protection de sécurité : le bac à sable sert à l'isolation fonctionnelle.

## Alternatives
Aucune nommée dans le README.

## Pour toi
Architecture front d'entreprise, sans rapport avec la data ou le MLOps.

