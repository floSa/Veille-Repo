# ARahim3/DigUp

> Local search across your files (images, PDF, audio, video, code) by meaning, with EmbeddingGemma 2.

## The problem
Classic searches find files by their name or text, not by what a photo shows or what a recording says.

## What it actually does
Indexes the folders you choose: the EmbeddingGemma 2 model (via llama.cpp) produces one vector per image, page, passage, video frame and 30 s audio window, stored in a SQLite file with an exact-word index. A query returns the matching page or second. Code search is optional.

## How it is wired
```mermaid
flowchart LR
  F["Tes dossiers"] --> R["Lecteurs de fichiers"]
  R --> E["EmbeddingGemma 2 sur llama.cpp"]
  E --> DB[("SQLite : vecteurs + index de mots")]
  Q["Ta requête"] --> E2["Partie texte du modèle"]
  E2 --> DB
```

## Trying it
```bash
brew install --cask arahim3/tap/digup
sudo apt install ./DigUp_x.y.z_amd64.deb
git clone https://github.com/ARahim3/DigUp && cd DigUp
swift build -c release && swift test
```

## Cost and gotchas
Free, local, no account and no announced telemetry; only the model download (865 MB) and the update check go out. First indexing is slow on CPU (several hours for a large photo library). Windows installer is unsigned.

## What it is not
Not an enterprise search engine: it is a single-user desktop app. On Windows and Linux, text inside screenshots is not read; macOS only.

## Alternatives
Spotlight and Windows Search: mentioned in the FAQ, they search by name, text and metadata and can be combined with DigUp.

## For you
Worth watching: a concrete example of local multimodal search, to try on a small folder before indexing a large library.
