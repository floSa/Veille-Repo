---
schema: 1
depot: ANDRETRIPOL/OpenGhost
source_readme_sha: 363e099454d45c51
ecrite_le: 2026-12-19
nature: app
deploiement: binaire
prerequis: [clé d'API, compte à créer]
cout: clé d'API à ta charge
maturite: expérimental
gouvernance: une personne
alertes: [mainteneur unique]
verdict: surveiller
---

# ANDRETRIPOL/OpenGhost

> Agent de bureau pour Windows, macOS et Linux qui exécute des commandes et illustre ses réponses par des schémas.

## Le problème
Les agents répondent surtout en texte ; expliquer un processus ou un plan demande des schémas faits à la main.

## Ce que ça fait vraiment
Agent Electron avec boucle et outils maison (commandes, fichiers, git, web), navigateur intégré avec son propre curseur, moteur de 43 types de dessins éditables, plans vérifiés avant clôture, routines, mémoire par discussion. Trois modes d'autonomie. Fonctionne avec ChatGPT, OpenAI, Claude, DeepSeek, OpenRouter ou un serveur local.

## Comment c'est branché
Schéma simplifié d'après la fiche, sans diagramme fourni.

```mermaid
flowchart LR
    U["Interface Electron"] --> A["Boucle d'agent"]
    A --> T["Outils commandes fichiers git"]
    A --> B["Navigateur intégré"]
    A --> M["Modèle fournisseur"]
    A --> D["Moteur de dessins"]
```

## Essayer
```
npm ci
npm start
npm run dist
```

## Coût et pièges
Node 22 requis pour compiler. Jetons facturés par ton fournisseur. Le mode « Full access » n'a aucune validation : à éviter hors bac à sable. Le navigateur agit dans tes comptes connectés.

## Ce que ce n'est pas
Pas un framework d'agents réutilisable. Les vérifications de plan ne garantissent pas l'exactitude des résultats.

## Alternatives
Aucune alternative nommée ; il se présente comme un agent écrit de zéro.

## Pour toi
À surveiller : agent visuel original, mais jeune, tenu par une personne et au navigateur qui agit dans tes comptes.

