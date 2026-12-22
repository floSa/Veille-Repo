---
schema: 1
depot: davidfowl/AspNetCoreDiagnosticScenarios
source_readme_sha: 64adb4b293bf1a08
ecrite_le: 2026-12-22
nature: doc
deploiement: rien à installer
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence non déclarée, dernier commit ancien]
verdict: ignorer
---

# davidfowl/AspNetCoreDiagnosticScenarios

> **Catalogue d'anti-patrons ASP.NET Core avec contrôleurs exécutables et guides de correction.**

## Le problème
Des erreurs comme `async void` ou un mauvais usage de `HttpClient` passent les tests et cassent en charge. Elles sont difficiles à reconnaître sans exemple.

## Ce que ça fait vraiment
Rassemble des problèmes rencontrés chez des clients, sur GitHub et Stack Overflow. Les contrôleurs de `Scenarios` reproduisent chaque cas (fuite mémoire, tâche lancée sans suivi, `HttpClient`) et les guides Markdown expliquent la correction, notamment sur la programmation asynchrone.

## Comment c'est branché
```mermaid
flowchart TD
  prg["Program.cs"] --> stp["Startup.cs"]
  stp --> av["AsyncVoidController.cs"]
  stp --> hcc["HttpClientController.cs"]
  stp --> ml["MemoryLeakController.cs"]
  ag["AsyncGuidance.md"] --> av
  hg["HttpClientGuidance.md"] --> hcc
```

## Essayer
Aucune commande documentée dans le README : lire les guides liés.

## Coût et pièges
Lecture gratuite, mais aucune licence déclarée : la réutilisation du code n'est pas autorisée par défaut. Dernier push en mai 2024, certains conseils peuvent dater.

## Ce que ce n'est pas
Pas une bibliothèque ni un analyseur automatique. Rien à intégrer dans un projet.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer hors d'un projet .NET : les leçons sur l'asynchrone sont propres à ASP.NET Core et ne concernent pas une pile Python.

