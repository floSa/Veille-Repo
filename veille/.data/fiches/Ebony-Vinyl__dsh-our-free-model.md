---
schema: 1
depot: Ebony-Vinyl/dsh-our-free-model
source_readme_sha: 7a00672d14163c97
ecrite_le: 2026-12-19
nature: extension
deploiement: autre
prerequis: [service tiers, compte à créer]
cout: freemium
maturite: utilisable
gouvernance: une personne
alertes: [licence à vérifier, dépend d'un SaaS]
verdict: ignorer
---

# Ebony-Vinyl/dsh-our-free-model

> Plugin et passerelle locale qui regroupe des modèles gratuits ou sur comptes tiers derrière une API compatible OpenAI.

## Le problème
Jongler entre des canaux gratuits, des comptes d'abonnement et des clés API, chacun avec son format.

## Ce que ça fait vraiment
Une passerelle locale (port 18899 par défaut) expose Chat Completions, Responses et Anthropic Messages. Elle route vers des passerelles gratuites tierces, onze canaux à compte et 76 fournisseurs à clé. Elle compresse les sorties d'outils, enchaîne des modèles en cascade et affiche l'usage. Fonctionne comme plugin DSH, en application de bureau ou en service autonome.

## Comment c'est branché
```mermaid
flowchart TD
  IDX["index.js"] --> AD["src/adapter.js"]
  AD --> AGG["src/aggregate.js"]
  AGG --> ACC["src/accounts"]
  AD --> TS["src/token-saver"]
  AD --> AN["src/anthropic.js"]
  STA["packages/standalone"] --> AD
```

## Essayer
```bash
dsh plugin --profile web add @ebony-vinyl/dsh-our-free-model
# ou, sans DSH, depuis la racine du dépôt :
npm run start:standalone
```

## Coût et pièges
Les quotas gratuits sont fournis par des tiers et peuvent être limités, facturés ou coupés. Le README prévient que le pool gratuit Kilo peut journaliser les prompts : rien de sensible. Le canal EAC exige une connexion GitHub et une étoile sur le dépôt. README en chinois.

## Ce que ce n'est pas
Ni un fournisseur de modèles, ni un service privé. Une licence est présente mais non identifiée par GitHub ; le README annonce MIT avec des composants GPL et AGPL embarqués.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer : dépendre de passerelles gratuites non garanties, avec fuite possible de prompts, ne convient pas à un usage data ou MLOps sérieux.

