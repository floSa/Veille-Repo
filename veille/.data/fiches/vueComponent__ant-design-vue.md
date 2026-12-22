---
schema: 1
depot: vueComponent/ant-design-vue
source_readme_sha: beca0e52c3ccd4cd
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: npm
prerequis: [Node]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [licence à vérifier]
verdict: surveiller
---

# vueComponent/ant-design-vue

> **Composants d'interface Vue** selon Ant Design, pour applications de gestion sur ordinateur.

## Le problème
Construire une interface d'entreprise cohérente composant par composant est lent.

## Ce que ça fait vraiment
Il fournit un jeu de composants Vue prêts à l'emploi qui partagent les ressources de design d'Ant Design React.
Utilitaires et thème communs, plus un site de documentation avec démos.

## Comment c'est branché
```mermaid
flowchart TD
  U["components/_util"] --> C["components/"]
  T["components/theme"] --> C
  C --> B["antd-tools"]
  C --> S["site/"]
  P["plugin/"] --> S
  Ts["tests/"] --> C
```

## Essayer
```bash
npm install ant-design-vue --save
```

## Coût et pièges
Gratuit, MIT selon le README mais non identifiée par GitHub. Demande un projet Vue.

## Ce que ce n'est pas
Pas conçu pour le mobile.
Pas la version officielle React d'Ant Design.

## Alternatives
non documenté

## Pour toi
À surveiller : choix raisonnable pour une console interne de suivi de modèles si ton équipe écrit en Vue.

