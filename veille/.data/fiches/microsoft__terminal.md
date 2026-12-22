---
schema: 1
depot: microsoft/terminal
source_readme_sha: 2502797b5b8fc4bb
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: []
verdict: adopter
---

# microsoft/terminal

> **Terminal moderne de Windows** et hôte console, pour les utilisateurs de la ligne de commande.

## Le problème
La console historique de Windows n'offre ni onglets ni rendu correct d'Unicode et des emojis.

## Ce que ça fait vraiment
Le dépôt contient Windows Terminal, avec onglets, thèmes et configuration, et l'hôte `conhost.exe`.
Les deux partagent un tampon de texte, un analyseur de séquences VT et un moteur de rendu DirectWrite.
Il communique avec les applications en ligne de commande via ConPTY.

## Comment c'est branché
```mermaid
flowchart TD
  app["TerminalApp"] --> core["TerminalCore"]
  core --> parser["terminal/parser"]
  core --> adapter["terminal/adapter"]
  core --> renderer["renderer/atlas"]
  host["src/host"] --> parser
```

## Essayer
```bash
winget install --id Microsoft.WindowsTerminal -e
```

## Coût et pièges
Gratuit. Windows 10 2004 minimum. Compiler exige Visual Studio 2026 et le SDK Windows 11 ; l'installation manuelle ne se met pas à jour seule.

## Ce que ce n'est pas
Pas un shell : PowerShell, cmd ou bash restent à part. Aucune version Linux ou macOS.

## Alternatives
Aucun dépôt alternatif nommé dans le README.

## Pour toi
À utiliser si ton poste est sous Windows avec WSL : c'est le terminal de référence pour travailler sur des environnements Linux depuis Windows.

