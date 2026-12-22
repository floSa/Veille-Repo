---
schema: 1
depot: ethereum-optimism/supersim
source_readme_sha: a7559956c7babd48
ecrite_le: 2026-12-22
nature: outil
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: entreprise
alertes: []
verdict: ignorer
---

# ethereum-optimism/supersim

> **Simulateur local** de la Superchain (un L1, plusieurs L2 OP Stack), pour développeurs de contrats.

## Le problème
Tester des messages entre chaînes exige de lancer plusieurs nœuds, contrats système et relayeurs à la main.

## Ce que ça fait vraiment
Démarre plusieurs nœuds anvil avec les contrats OP Stack prédéployés et des contrats factices ERC20.
Peut forker des chaînes distantes (op, base, zora).
Simule les dépôts L1 vers L2 et les messages entre L2.
L'orchestrateur pilote anvil, le module interop relaie les messages.

## Comment c'est branché
```mermaid
flowchart TD
  A["cmd/main.go"] --> B["config/cli.go"]
  B --> C["supersim.go"]
  C --> D["orchestrator/orchestrator.go"]
  D --> E["anvil/anvil.go"]
  D --> F["opsimulator/opsimulator.go"]
  F --> G["interop : relayer.go"]
```

## Essayer
```bash
brew install ethereum-optimism/tap/supersim
supersim
supersim fork --chains=op,base,zora
```

## Coût et pièges
Gratuit. Il faut `anvil` (Foundry) installé au préalable.
Sur un fork, les contrats d'interop demandent le drapeau `--interop.enabled`.

## Ce que ce n'est pas
Ce n'est pas un réseau de test public ni un outil de production.
Il ne couvre que l'écosystème OP Stack.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer pour un profil data et IA, car c'est un outil de développement blockchain sans lien avec ces métiers.

