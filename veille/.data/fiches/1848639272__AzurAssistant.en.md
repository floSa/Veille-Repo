# 1848639272/AzurAssistant

> Windows automation assistant for a Chinese mobile game, using image recognition and OCR.

## The problem
The game's daily tasks (rewards, dungeons, gathering) are repetitive.

## What it actually does
A WPF application that captures the game screen, recognizes elements with OpenCV and a local PaddleOCR OCR, then sends keystrokes and clicks. It handles recorded routes, combat, the home hub and a cloud gaming mode. Automatic updates from GitHub Releases. The README is in Chinese and very detailed.

## How it is wired

```mermaid
flowchart TD
  A["Bootstrapper.cs"] --> B["TaskRunner.cs"]
  B --> C["RouteTask.cs"]
  D["WindowsGraphicsFrameSource.cs"] --> E["OpenCvTemplateMatcher.cs"]
  D --> F["PpOcrReader.cs"]
  C --> G["InputCoordinator.cs"]
  G --> H["WindowsGameInput.cs"]
```

## Trying it
```bash
dotnet build AzurAssistant.sln -c Release
.\AzurAssistant.exe --run-daily
.\AzurAssistant.exe --run-daily --task-group "采集路线" --exit-after-daily
```

## Cost and gotchas
Free. Windows 10 2004 or later, specific resolutions. Building requires the .NET 10 SDK (not listed). Automating a game may violate its rules; the option to start as administrator elevates privileges.

## What it is not
Not a general-purpose tool: it is tied to a single game and its screenshots.

## Alternatives
No alternative named.

## For you
Ignore: the computer vision plus OCR idea is interesting, but this code is glued to a specific game and to Windows.
