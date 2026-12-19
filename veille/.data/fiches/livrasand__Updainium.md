---
schema: 1
depot: livrasand/Updainium
source_readme_sha: 1366e22ad270ea1c
ecrite_le: 2026-12-19
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence copyleft, mainteneur unique]
verdict: surveiller
---

# livrasand/Updainium

> Application de bureau qui suit les releases GitHub, GitLab ou Gitea de tes logiciels et les met à jour.

## Le problème
Les logiciels distribués seulement en releases (exe, dmg, AppImage) ne passent par aucun gestionnaire de paquets et se périment sans prévenir.

## Ce que ça fait vraiment
Tu ajoutes l'URL d'un dépôt. L'application surveille ses releases, choisit l'installeur adapté à ton OS et à ton architecture, vérifie le SHA-256 s'il est publié, puis ouvre l'installeur après ton accord. Elle détecte la version installée, gère les plugins locaux et sauvegarde la liste en JSON ou Gist.

## Comment c'est branché
Schéma simplifié d'après la fiche, sans diagramme fourni.

```mermaid
flowchart LR
  A[URL du dépôt] --> B[Surveillance des releases]
  B --> C[Choix de l'asset OS/arch]
  C --> D[Téléchargement HTTPS + SHA-256]
  D --> E[Confirmation utilisateur]
  E --> F[Ouverture de l'installeur]
```

## Essayer
Aucune commande documentée dans le README : télécharger un installeur depuis les releases, puis coller l'URL d'un dépôt (par exemple `https://github.com/livrasand/Updainium`) dans l'application.

## Coût et pièges
Gratuit, sans compte. Binaires non signés : Gatekeeper sur macOS, SmartScreen sur Windows. Un jeton GitHub optionnel augmente les limites d'API. Les mises à jour d'Updainium sont manuelles.

## Ce que ce n'est pas
Ce n'est pas un gestionnaire de paquets : il complète apt, winget ou Homebrew. Il n'installe rien en silence. Les dépôts privés ne sont pas un usage documenté.

## Alternatives
Obtainium : version Android dont Updainium s'inspire.

## Pour toi
Surveiller : utile pour suivre des outils publiés seulement en releases sur ton poste, mais hors du cœur data / IA et tenu par une seule personne.

