---
schema: 1
depot: sharkdp/fd
source_readme_sha: 6183584f7f2115eb
ecrite_le: 2026-12-22
nature: outil
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: []
verdict: adopter
---

# sharkdp/fd

> **Commande de recherche de fichiers**, alternative simple à `find`, pour quiconque travaille au terminal.

## Le problème
La syntaxe de `find` est verbeuse, et il fouille par défaut les dossiers cachés ou ignorés qui noient les résultats.

## Ce que ça fait vraiment
Recherche par expression régulière ou glob, en parcourant les répertoires en parallèle.
Ignore par défaut les fichiers cachés et ceux de `.gitignore`, avec la casse intelligente.
Filtre par type, extension, taille, date ou propriétaire.
Lance une commande par résultat (`-x`) ou une seule sur tous (`-X`).

## Comment c'est branché
```mermaid
flowchart TD
  MAIN["main.rs"] --> CLI["cli.rs"]
  MAIN --> CFG["config.rs"]
  MAIN --> WALK["walk.rs"]
  CFG --> FILT["filtres"]
  WALK --> OUT["output.rs"]
  WALK --> EXEC["exec/mod.rs"]
```

## Essayer
```bash
apt install fd-find
cargo install fd-find
fd -e md
fd -H -E .git
```

## Coût et pièges
Sous Debian et Ubuntu, le binaire s'appelle `fdfind` : ajouter un lien symbolique. Compiler depuis les sources demande Rust 1.90 ou plus.

## Ce que ce n'est pas
Pas un remplaçant complet de `find`, de l'aveu du README. Il ne cherche pas dans le contenu des fichiers, et `-X rm` supprime sans demander.

## Alternatives
Aucun concurrent nommé hors `find` ; ripgrep est cité comme complément pour chercher dans le contenu.

## Pour toi
À adopter : retrouver vite un notebook ou un checkpoint dans une arborescence de projets ne coûte rien à installer.

