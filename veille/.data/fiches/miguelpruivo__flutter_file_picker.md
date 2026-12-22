---
schema: 1
depot: miguelpruivo/flutter_file_picker
source_readme_sha: 8c35e0c9f9575f00
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: []
verdict: ignorer
---

# miguelpruivo/flutter_file_picker

> **Plugin Flutter** pour choisir des fichiers et dossiers avec l'explorateur natif de chaque plateforme.

## Le problème
Ouvrir un sélecteur de fichiers diffère entre Android, iOS, bureau et web.

## Ce que ça fait vraiment
Sélection simple ou multiple, filtre d'extension, choix de dossier et dialogue d'enregistrement.
Architecture fédérée : une interface commune et un paquet par plateforme.
La maintenance a changé de main depuis son créateur, Miguel Ruivo.

## Comment c'est branché
```mermaid
flowchart TD
  R["pubspec.yaml"] --> PI["platform_interface"]
  PI --> A["android"]
  PI --> D["darwin"]
  PI --> L["linux"]
  PI --> W["web"]
  EX["example/lib/main.dart"] --> PI
```

## Essayer
```bash
# pubspec.yaml : file_picker: ^13.0.0
```
Puis `FilePicker.pickFile()` en Dart ; aucune commande shell documentée.

## Coût et pièges
Gratuit ; besoin réel : Flutter. La v13 change `PlatformFile.length()` en `Future`. macOS demande des autorisations.

## Ce que ce n'est pas
Pas un gestionnaire de fichiers ni un service d'envoi.

## Alternatives
Aucun dépôt alternatif nommé dans le README.

## Pour toi
À ignorer sauf si tu développes une application Flutter.

