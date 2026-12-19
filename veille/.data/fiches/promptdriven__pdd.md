---
schema: 1
depot: promptdriven/pdd
source_readme_sha: cc2d25741d6890bd
ecrite_le: 2026-12-19
nature: outil
deploiement: npm
prerequis: [Node, compte à créer]
cout: gratuit
maturite: utilisable
gouvernance: entreprise
alertes: [dépend d'un SaaS]
verdict: surveiller
---

# promptdriven/pdd

> Développement piloté par les prompts : prévisualiser et vérifier un comportement dans Claude Code ou Codex avant de générer le code.

## Le problème
Les erreurs d'intention se découvrent après la génération du code, d'où des allers-retours coûteux entre code et revue.

## Ce que ça fait vraiment
S'installe comme commande `/pdd` dans Claude Code, Codex ou Antigravity. Les prompts restent la source de vérité : on les ajuste sur un aperçu en direct, puis l'agent génère le code, le vérifie contre les prompts et peut ouvrir une PR. Des vérifications hors ligne existent (`pdd lint`, `pdd draw --check`).

## Comment c'est branché
Schéma simplifié d'après la fiche, sans diagramme fourni.
```mermaid
flowchart LR
  A[Agent: Claude Code / Codex] --> B[/pdd skill]
  B --> C[pdd-cli]
  C --> D[PDD Cloud: Prompt Interpreter]
  C --> E[Aperçu en direct]
  C --> F[Code généré + vérification]
```

## Essayer
```bash
npm install -g @promptdriven/pdd && pdd setup
pdd request-access
pdd doctor
```

## Coût et pièges
Node.js 22.16 ou plus. L'accès au Prompt Interpreter passe par `gh auth login` puis une demande d'accès à PDD Cloud : approbation requise. Le tarif du cloud n'est pas documenté dans le README.

## Ce que ce n'est pas
Pas un générateur autonome : il travaille dans ton agent. Pas utilisable hors ligne pour l'essentiel, seuls lint et draw le sont.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À surveiller : l'idée de prompts vérifiés contre le code est intéressante, mais la dépendance à un accès cloud soumis à approbation freine l'adoption.

