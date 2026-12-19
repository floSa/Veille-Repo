---
schema: 1
depot: 1848639272/AzurAssistant
source_readme_sha: bc7fcd2bee0aaabe
ecrite_le: 2026-12-19
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence copyleft, mainteneur unique]
verdict: ignorer
---

# 1848639272/AzurAssistant

> Assistant d'automatisation sous Windows pour un jeu mobile chinois, par reconnaissance d'image et OCR.

## Le problème
Les tâches quotidiennes du jeu (récompenses, donjons, collecte) sont répétitives.

## Ce que ça fait vraiment
Application WPF qui capture l'écran du jeu, reconnaît les éléments par OpenCV et un OCR PaddleOCR local, puis envoie touches et clics. Elle gère des routes enregistrées, des combats, le centre d'accueil et un mode jeu en nuage. Mises à jour automatiques depuis GitHub Releases. README en chinois, très détaillé.

## Comment c'est branché

```mermaid
flowchart TD
  A["Bootstrapper.cs"] --> B["TaskRunner.cs"]
  B --> C["RouteTask.cs"]
  D["WindowsGraphicsFrameSource.cs"] --> E["OpenCvTemplateMatcher.cs"]
  D --> F["PpOcrReader.cs"]
  C --> G["InputCoordinator.cs"]
  G --> H["WindowsGameInput.cs"]
```

## Essayer
```bash
dotnet build AzurAssistant.sln -c Release
.\AzurAssistant.exe --run-daily
.\AzurAssistant.exe --run-daily --task-group "采集路线" --exit-after-daily
```

## Coût et pièges
Gratuit. Windows 10 2004 ou plus, résolutions précises. Compilation : SDK .NET 10 (non listé). Automatiser un jeu peut contrevenir à ses règles ; l'option de démarrage en administrateur élève les droits.

## Ce que ce n'est pas
Ce n'est pas un outil généraliste : il est lié à un seul jeu et à ses captures d'écran.

## Alternatives
Aucune alternative nommée.

## Pour toi
Ignorer : l'idée vision par ordinateur plus OCR est intéressante, mais ce code est collé à un jeu précis et à Windows.

