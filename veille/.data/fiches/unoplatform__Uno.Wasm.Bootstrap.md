---
schema: 1
depot: unoplatform/Uno.Wasm.Bootstrap
source_readme_sha: 1f92ce8fc3a9e479
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: [licence à vérifier]
verdict: ignorer
---

# unoplatform/Uno.Wasm.Bootstrap

> **Paquet qui lance des assemblies .NET en WebAssembly dans le navigateur.**

## Le problème
Exécuter du .NET dans un navigateur demande de compiler, lier et amorcer le runtime.

## Ce que ça fait vraiment
Des tâches MSBuild préparent les ressources et `index.html`, puis un amorceur TypeScript charge le runtime. Seule la sortie console est fournie. Options documentées : threads, PWA, profilage, obfuscation.

## Comment c'est branché
```mermaid
flowchart TD
  ST["ShellTask.cs"] --> GN["GenerateUnoNativeAssetsTask.cs"]
  GN --> IH["IndexHtmlHelper.cs"]
  IH --> PW["PwaManifestHelper.cs"]
  GN --> EP["ts/Entrypoint.ts"]
  EP --> BS["Bootstrapper.ts"]
  GN --> WC["Uno.Wasm.WebCIL"]
```

## Essayer
Aucune commande documentée dans le README.

## Coût et pièges
Basé sur le SDK WebAssembly de .NET 9. Gratuit ; la licence n'est pas identifiée par GitHub.

## Ce que ce n'est pas
Ne fournit pas d'interface utilisateur : il faut Uno Platform pour cela. Ce n'est pas un framework web autonome.

## Alternatives
- praeclarum (OOui Wasm) : travail dont ce paquet s'inspire.

## Pour toi
À ignorer : écosystème .NET front, loin d'un stack data Python.

