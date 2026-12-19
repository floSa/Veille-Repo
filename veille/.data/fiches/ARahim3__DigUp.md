---
schema: 1
depot: ARahim3/DigUp
source_readme_sha: 2a705a06fafdc343
ecrite_le: 2026-12-19
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: expérimental
gouvernance: une personne
alertes: [mainteneur unique]
verdict: surveiller
---

# ARahim3/DigUp

> Recherche locale dans tes fichiers (images, PDF, audio, vidéo, code) par le sens, avec EmbeddingGemma 2.

## Le problème
Les recherches classiques trouvent les fichiers par leur nom ou leur texte, pas par ce qu'une photo montre ou ce qu'un enregistrement dit.

## Ce que ça fait vraiment
Indexe les dossiers choisis : le modèle EmbeddingGemma 2 (via llama.cpp) produit un vecteur par image, page, passage, image de vidéo et fenêtre audio de 30 s, stocké dans un fichier SQLite avec un index de mots exacts. Une requête renvoie la page ou la seconde correspondante. La recherche de code est optionnelle.

## Comment c'est branché
```mermaid
flowchart LR
  F["Tes dossiers"] --> R["Lecteurs de fichiers"]
  R --> E["EmbeddingGemma 2 sur llama.cpp"]
  E --> DB[("SQLite : vecteurs + index de mots")]
  Q["Ta requête"] --> E2["Partie texte du modèle"]
  E2 --> DB
```

## Essayer
```bash
brew install --cask arahim3/tap/digup
sudo apt install ./DigUp_x.y.z_amd64.deb
git clone https://github.com/ARahim3/DigUp && cd DigUp
swift build -c release && swift test
```

## Coût et pièges
Gratuit, local, sans compte ni télémétrie annoncée ; seul le téléchargement du modèle (865 Mo) et la vérification de mise à jour sortent. Première indexation longue sur CPU (plusieurs heures pour une grosse photothèque). Installeur Windows non signé.

## Ce que ce n'est pas
Pas un moteur de recherche d'entreprise : c'est une app de bureau mono-utilisateur. Sous Windows et Linux, le texte dans les captures n'est pas lu ; macOS seulement.

## Alternatives
Spotlight et Windows Search : cités dans la FAQ, ils cherchent par nom, texte et métadonnées et se combinent avec DigUp.

## Pour toi
À surveiller : exemple concret de recherche multimodale locale, à essayer sur un petit dossier avant d'indexer une grosse bibliothèque.

