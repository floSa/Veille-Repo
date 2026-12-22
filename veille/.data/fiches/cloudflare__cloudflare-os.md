---
schema: 1
depot: cloudflare/cloudflare-os
source_readme_sha: b15832298edefa21
ecrite_le: 2026-12-22
nature: service
deploiement: autre
prerequis: [Node, clé d'API, compte à créer]
cout: clé d'API à ta charge
maturite: expérimental
gouvernance: entreprise
alertes: [dépend d'un SaaS]
verdict: surveiller
---

# cloudflare/cloudflare-os

> **Environnement d'agents IA** d'entreprise, avec mini-applications en bac à sable et accès contrôlés.

## Le problème
Donner aux agents l'accès aux outils internes oblige à choisir entre tout approuver à la main et tout autoriser.

## Ce que ça fait vraiment
Un chat d'agents construit des « gadgets », applications privées partageables et modifiables.
Des Gatekeepers limitent l'accès à chaque ressource, journalisent et soumettent les effets de bord à approbation.
L'approbation est différée : le résultat est simulé pendant que l'agent continue.
Le modèle de langage est au choix, y compris auto-hébergé.

## Comment c'est branché
```mermaid
flowchart TD
  FE["workshop-frontend"] --> BE["workshop-backend"]
  BE --> GG["gatekeeper-google"]
  BE --> GM["gatekeeper-microsoft"]
  CFG["wrangler.jsonc"] --> BE
  REL["scripts/release"] --> CFG
```

## Essayer
```bash
pnpm run-local
pnpm dev-server
pnpm dev-client
```

## Coût et pièges
Modèle de langage à fournir, identifiants OAuth par service ; déploiement documenté sur compte Cloudflare.
Le lancement local n'est pas fait pour la production, et l'hébergement sur son propre `workerd` est « à venir ».

## Ce que ce n'est pas
Pas un système d'exploitation. Version en accès anticipé, avec des aspérités reconnues.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À surveiller de près pour son modèle d'autorisations d'agents, transposable même sans adopter la plateforme.

