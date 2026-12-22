---
schema: 1
depot: Eugeny/tabby
source_readme_sha: afda31192ba70317
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: []
verdict: surveiller
---

# Eugeny/tabby

> **Émulateur de terminal** avec clients SSH et série, pour Windows, macOS et Linux.

## Le problème
Jongler entre terminal, client SSH, transfert de fichiers et console série fragmente le travail.

## Ce que ça fait vraiment
Application Electron avec onglets, panneaux, profils de shell et gestionnaire de connexions SSH (redirection de ports, hôtes de rebond, agent).
Secrets conservés dans un conteneur chiffré.
Des plugins s'installent depuis les réglages, dont un serveur MCP.

## Comment c'est branché
```mermaid
flowchart TD
  main["tabby-electron"] --> entry["entry.ts"]
  entry --> loader["pluginManager.ts"]
  loader --> ssh["tabby-ssh"]
  loader --> serial["tabby-serial"]
  loader --> local["tabby-local"]
  local --> pty["pty.ts"]
  entry --> xterm["xtermFrontend.ts"]
```

## Essayer
Aucune commande documentée : télécharger la dernière version ou utiliser les dépôts Debian ou RPM.

## Coût et pièges
Gratuit sous MIT. Gourmand en mémoire, de l'aveu du README ; près de 2 900 issues ouvertes.

## Ce que ce n'est pas
Pas un shell, ni un remplaçant de Cygwin, ni un terminal léger.

## Alternatives
- Conemu : cité par le README quand la mémoire compte.
- Alacritty : terminal plus léger, même raison.

## Pour toi
Pratique si tu te connectes à plusieurs serveurs de calcul depuis Windows ; sinon ton terminal actuel suffit.

