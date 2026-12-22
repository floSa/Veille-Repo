---
schema: 1
depot: fsnotify/fsnotify
source_readme_sha: a92b85a27e873dc3
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: []
verdict: surveiller
---

# fsnotify/fsnotify

> **Bibliothèque Go de notifications du système de fichiers**, commune à Linux, Windows, macOS et BSD.

## Le problème
Chaque système a sa propre API pour signaler qu'un fichier change.
Sans couche commune, il faut écrire un backend par plateforme ou interroger le disque en boucle.

## Ce que ça fait vraiment
Une API unique dans `fsnotify.go` : on crée un Watcher, on ajoute des chemins, on lit les canaux `Events` et `Errors`.
Selon l'OS, le backend compilé est inotify, kqueue, ReadDirectoryChangesW ou FEN.
fanotify, FSEvents et le polling ne sont pas pris en charge.

## Comment c'est branché
```mermaid
flowchart TD
  FS["fsnotify.go Watcher"] --> INO["backend_inotify.go"]
  FS --> KQ["backend_kqueue.go"]
  FS --> WIN["backend_windows.go"]
  FS --> FEN["backend_fen.go"]
  INO --> INT["internal/internal.go"]
  CMD["cmd/fsnotify/main.go"] --> FS
```

## Essayer
```bash
go run ./cmd/fsnotify
```

## Coût et pièges
Go 1.23 minimum. Pas de surveillance récursive : ajouter chaque dossier. Sous Linux, les limites `max_user_watches` et `max_user_instances` se remplissent vite.
NFS, SMB, `/proc` et `/sys` n'émettent rien.

## Ce que ce n'est pas
Ce n'est pas un service de synchronisation ni un planificateur de tâches.
Surveiller un fichier isolé se casse avec les écritures atomiques : surveiller le dossier parent.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À surveiller : utile seulement si tu écris en Go un agent qui réagit à l'arrivée de fichiers, sinon rien à en tirer en Python.

