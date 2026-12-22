---
schema: 1
depot: f/textream
source_readme_sha: a195a8df4d070a43
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: []
verdict: surveiller
---

# f/textream

> **Téléprompteur libre pour Mac, iPhone et iPad** qui suit la voix, pour orateurs et streamers.

## Le problème
Lire un script tout en regardant la caméra est difficile avec un document classique.

## Ce que ça fait vraiment
Trois modes : suivi mot à mot, défilement constant, défilement activé par la voix.
Affichage en surimpression, fenêtre flottante ou plein écran.
Contrôle à distance par navigateur et mode metteur en scène via WebSocket.
L'application iOS enregistre la vidéo sans incruster le texte.

## Comment c'est branché
```mermaid
flowchart TD
  ED["ContentView.swift"] --> SVC["TextreamService.swift"]
  SVC --> OV["NotchOverlayController.swift"]
  OV --> SP["SpeechRecognizer.swift"]
  SVC --> BR["BrowserServer.swift"]
  SVC --> DIR["DirectorServer.swift"]
```

## Essayer
```bash
brew install textream
git clone https://github.com/f/textream.git
```

## Coût et pièges
macOS 15 minimum. La reconnaissance vocale peut envoyer l'audio à Apple.
Le trafic distant n'est pas chiffré : réseau local de confiance seulement.

## Ce que ce n'est pas
Pas disponible sous Windows ou Linux.
La version Director ne gère qu'une page de texte.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À surveiller : pratique pour enregistrer des démos ou tutoriels si tu as un Mac, sans lien direct avec la data.

