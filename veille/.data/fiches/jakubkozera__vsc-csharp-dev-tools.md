---
schema: 1
depot: jakubkozera/vsc-csharp-dev-tools
source_readme_sha: f4f53d5866d54cc9
ecrite_le: 2026-12-19
nature: extension
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence à vérifier, mainteneur unique]
verdict: ignorer
---

# jakubkozera/vsc-csharp-dev-tools

> Extension VS Code pour développeurs C# : explorateur de solution, NuGet, tests, templates.

## Le problème
Dans VS Code, le travail .NET reste dispersé entre commandes CLI et extensions séparées.

## Ce que ça fait vraiment
Explorateur de solutions .sln, gestionnaire NuGet, intégration des tests (MSTest, xUnit, NUnit), génération de fichiers depuis des templates, repérage des symboles inutilisés, valeurs de débogage en ligne, dialogue de migration Entity Framework, signets. Le dépôt décrit aussi un volet agents IA / MCP. La partie du code fournie ici n'est que le site de documentation Astro.

## Comment c'est branché
```mermaid
flowchart TD
  A["package.json"] --> B["astro.config.mjs"]
  B --> C["src/components/AskAssistant.tsx"]
  B --> D["src/components/FeedbackForm.tsx"]
  E["src/content.config.ts"] --> F["src/content/docs/solution-explorer"]
  E --> G["src/content/docs/testing-integration"]
```

## Essayer
Aucune commande documentée. Prérequis : VS Code 1.100.0 ou plus et un espace de travail contenant une solution .sln.

## Coût et pièges
Gratuit. L'installation n'est pas décrite dans ce README. Licence non identifiée par GitHub : à lire avant tout usage en entreprise.

## Ce que ce n'est pas
Pas un IDE complet : il ajoute des fonctions à VS Code. Les extraits de README sont surtout des plans de sections, peu de détails vérifiables.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer : outillage C# / .NET sans lien avec le profil data / IA / MLOps, et licence à clarifier.

