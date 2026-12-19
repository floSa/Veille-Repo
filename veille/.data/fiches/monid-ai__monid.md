---
schema: 1
depot: monid-ai/monid
source_readme_sha: 070bdf28c7e14f7c
ecrite_le: 2026-12-19
nature: bibliothèque
deploiement: autre
prerequis: [aucun]
cout: clé d'API à ta charge
maturite: utilisable
gouvernance: entreprise
alertes: [dépend d'un SaaS]
verdict: surveiller
---

# monid-ai/monid

> Couche de connecteurs déclaratifs qui donne aux agents un accès unique à plus de 2 000 outils d'API.

## Le problème
Chaque fournisseur d'API (recherche web, enrichissement, médias) a sa propre authentification, ses schémas et son mode de facturation, ce qui fige le choix d'un fournisseur dans le code.

## Ce que ça fait vraiment
Décrit chaque fournisseur et endpoint de façon déclarative (TypeScript, Zod) : requête, entrées, sorties et modèle d'usage facturé sur la réponse brute. Un moteur commun exécute tout. La plateforme hébergée propose `discover` (classement par prix, santé, latence), `inspect` et l'appel. Le dépôt sert à écrire et tester des connecteurs avec des réponses enregistrées.

## Comment c'est branché
```mermaid
flowchart LR
  DEF["connectors/ provider.ts + endpoint.ts"] --> COMP["shared/compiler"]
  COMP --> ENG["engine/ (validation, transport, usage)"]
  ENG --> VND["API du fournisseur"]
  FIX["fixtures/*.json"] --> TEST["deno task test"]
  ENG --> TEST
```

## Essayer
```bash
git clone https://github.com/monid-ai/monid.git
cd monid
deno task check && deno task test
deno task catalog providers
```

## Coût et pièges
Deno 2.x requis (absent de la liste). Un appel réel demande la clé du fournisseur (par exemple `TINYFISH_CREDENTIALS_API_KEY`). Le service hébergé meter chaque appel et n'est pas dans ce dépôt. Les connecteurs contribués sont revus à la main par l'éditeur.

## Ce que ce n'est pas
Ce n'est pas la plateforme : le dépôt n'est que la couche connecteurs et le moteur. Le catalogue de 2 000 outils est celui de leur service.

## Alternatives
Aucune alternative nommée dans le README ; « OpenRouter pour les outils » sert de point de comparaison.

## Pour toi
À surveiller : l'idée d'un annuaire d'outils choisi à l'appel est utile pour des agents, mais l'intérêt dépend d'une plateforme hébergée que tu ne contrôles pas.

