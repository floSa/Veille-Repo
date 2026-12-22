---
schema: 1
depot: crazysmile-PhD/downkyicore
source_readme_sha: a23285735741c33a
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [compte à créer]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence copyleft, mainteneur unique]
verdict: ignorer
---

# crazysmile-PhD/downkyicore

> **Téléchargeur de vidéos** Bilibili multiplateforme en .NET et Avalonia.

## Le problème
Bilibili ne permet pas de conserver simplement vidéos, sous-titres et danmaku hors ligne.

## Ce que ça fait vraiment
Analyse vidéos, collections, séries, cours, favoris et historique.
Télécharge audio, vidéo, couvertures, danmaku et sous-titres en plusieurs connexions avec reprise.
Fusionne avec FFmpeg, inclus, et exporte des journaux avec cookies et identifiants masqués.

## Comment c'est branché
```mermaid
flowchart TD
  D["DownKyi.Desktop"] --> A["DownKyi.Application"]
  A --> Dom["DownKyi.Domain"]
  I["DownKyi.Infrastructure"] --> A
  I --> C["DownKyi.Core"]
  D --> I
  T["Architecture.Tests"] --> D
```

## Essayer
```powershell
dotnet run --project .\DownKyi\DownKyi.csproj
```

## Coût et pièges
Publication autonome avec .NET et FFmpeg. La compilation demande le SDK .NET 10. La connexion passe par QR code ou cookie de session, à protéger.

## Ce que ce n'est pas
Pas un hébergeur de contenu. Le contenu reste la propriété de ses auteurs et le README réserve l'usage à l'étude.

## Alternatives
- 哔哩下载姬 (version Windows) : la base dont ce portage découle.

## Pour toi
Ignorer : téléchargeur grand public, avec des questions de droits pour tout usage en corpus.

