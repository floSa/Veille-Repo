---
schema: 1
depot: alexpasmantier/television
source_readme_sha: 907c834be69dea23
ecrite_le: 2026-12-22
nature: outil
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [mainteneur unique]
verdict: surveiller
---

# alexpasmantier/television

> **Chercheur flou en terminal** piloté par des canaux de données configurables en TOML.

## Le problème
Retrouver un fichier, un dépôt, une variable ou un conteneur demande des commandes différentes à chaque fois.

## Ce que ça fait vraiment
Filtre en temps réel une source de données avec aperçu à côté. Fichiers, contenu, dépôts git sont des canaux ; on en crée d'autres en déclarant une commande source, un aperçu et des raccourcis. S'intègre aux shells (Ctrl+T, Ctrl+R) et aux éditeurs.

## Comment c'est branché
```mermaid
flowchart TD
  MN["main.rs"] --> AP["app.rs"]
  AP --> TV["television.rs"]
  CB["cable.rs"] --> CH["channels/channel.rs"]
  TV --> CH
  CH --> MT["matcher/worker.rs"]
  TV --> PV["previewer/mod.rs"]
  TV --> RN["render.rs"]
```

## Essayer
```bash
brew install television
cargo install --locked television
tv
tv text
tv git-repos
```

## Coût et pièges
Gratuit. L'installation rapide passe par `curl | bash` : préférer un gestionnaire de paquets. Les canaux appellent des commandes externes qui doivent être présentes.

## Ce que ce n'est pas
Ce n'est pas un moteur de recherche sémantique ni un remplaçant du shell. Un canal exécute des commandes : relire ceux venant d'ailleurs.

## Alternatives
Aucune nommée comme remplaçante ; telescope.nvim est cité dans les remerciements.

## Pour toi
Pratique au quotidien pour naviguer entre dépôts, conteneurs et journaux ; gain réel mais modeste si tu as déjà un chercheur flou.

