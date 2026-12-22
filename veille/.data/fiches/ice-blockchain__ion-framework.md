---
schema: 1
depot: ice-blockchain/ion-framework
source_readme_sha: f6713ad0e7a04aab
ecrite_le: 2026-12-22
nature: app
deploiement: compilation
prerequis: [service tiers]
cout: gratuit
maturite: expérimental
gouvernance: entreprise
alertes: [licence à vérifier]
verdict: ignorer
---

# ice-blockchain/ion-framework

> **Application Flutter** pour créer et déployer des applications décentralisées multiplateformes.

## Le problème
Construire une DApp sur plusieurs systèmes multiplie le code d'identité, d'échange et d'interface.

## Ce que ça fait vraiment
Monorepo géré par Melos : code métier dans `lib/app`, paquets d'identité, d'échange, d'analyse de jetons et d'étiquetage de contenu.
Données locales via les schémas drift.
Cibles iOS, Android, macOS, Windows et Linux.

## Comment c'est branché
```mermaid
flowchart TD
MAIN["lib/main.dart"] --> LAPP["lib/app"]
LAPP --> IDC["ion_identity_client"]
LAPP --> SWAP["ion_swap_client"]
LAPP --> TOK["ion_token_analytics"]
LAPP --> DRIFT["drift_schemas"]
MELOS["melos.yaml"] --> IDC
```

## Essayer
```bash
./scripts/configure_env.sh staging
./scripts/asdf.sh
./scripts/bootstrap.sh
./scripts/generate_code.sh && ./scripts/generate_locales.sh
asdf exec flutter run --dart-define-from-file=.app.env
```

## Coût et pièges
Les fichiers d'environnement et les clés sont dans un dépôt de secrets séparé : sans lui, le lancement documenté ne fonctionne pas.
Licence non identifiée par GitHub.

## Ce que ce n'est pas
Pas un framework prêt à l'emploi pour un tiers malgré son nom : le README décrit la mise en route de l'application interne.

## Alternatives
Aucune nommée dans le README.

## Pour toi
Ignorer, car l'accès aux secrets est nécessaire et le domaine blockchain ne touche pas la data ou le MLOps.

