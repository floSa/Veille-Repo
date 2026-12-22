---
schema: 1
depot: Tencent/puerts
source_readme_sha: 5b76ef1907ac3f69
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

# Tencent/puerts

> **Scripting multilangage** pour Unity, Unreal et .NET, avec ponts vers C# et C++.

## Le problème
Itérer sur la logique d'un jeu en C++ ou C# impose des recompilations et ferme l'accès aux écosystèmes de scripts.

## Ce que ça fait vraiment
Exécute TypeScript, Lua ou Python dans Unity (JavaScript et TypeScript seuls sous Unreal), avec une API `ScriptEnv` commune et des déclarations de types générées. Puerts.AI ajoute un assistant éditeur et un serveur MCP intégré à Unity.

## Comment c'est branché
```mermaid
flowchart TD
  UN["unity/native"] --> UP["unity/upms"]
  UA["unity/agent_proj"] --> UP
  NUG["unity/nuget"] --> UN
  PL["unreal/Puerts"] --> TP["unreal/TestProject"]
  DOC["doc"] --> UP
  DOC --> PL
```

## Essayer
Aucune commande shell : le README montre du C# (`new ScriptEnv(new BackendPython())`) et renvoie aux guides d'installation.

## Coût et pièges
Gratuit. Il faut un moteur de jeu. Le backend Python est limité au bureau, QuickJS n'a pas de débogage. Un modèle de langage pour l'assistant n'est pas fourni (coût non documenté).

## Ce que ce n'est pas
Ce n'est pas un moteur de jeu ni un pont Python généraliste pour la data.

## Alternatives
Aucune nommée dans le README.

## Pour toi
Seul le serveur MCP à outil unique est une idée de conception à noter pour tes agents ; le reste concerne le jeu.

