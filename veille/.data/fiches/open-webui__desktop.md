---
schema: 1
depot: open-webui/desktop
source_readme_sha: fb93be8287631b22
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [beaucoup de RAM]
cout: gratuit
maturite: expérimental
gouvernance: communauté
alertes: [licence copyleft]
verdict: surveiller
---

# open-webui/desktop

> Application de bureau Open WebUI, pour discuter avec des modèles locaux ou distants sans Docker.

## Le problème
Installer Open WebUI demande d'ordinaire un terminal ou un conteneur.
Basculer entre plusieurs serveurs est fastidieux.

## Ce que ça fait vraiment
Elle lance Open WebUI sur la machine ou se connecte à un serveur existant, avec plusieurs connexions simultanées.
Un moteur llama.cpp optionnel télécharge et exécute des modèles hors ligne.
Un raccourci ouvre une barre de chat flottante avec capture d'écran, et un autre la dictée vocale.
Les mises à jour arrivent en tâche de fond.

## Comment c'est branché
```mermaid
flowchart TD
  app["App.svelte"] --> main["Main.svelte"]
  main --> conn["Connections.svelte"]
  proc["index.ts Electron"] --> llama["llamacpp.ts"]
  llama --> hf["huggingface.ts"]
  proc --> host["Open WebUI local"]
  conn --> remote["Serveur Open WebUI distant"]
```

## Essayer
Aucune commande documentée : télécharger l'installateur de sa plateforme depuis les releases.

## Coût et pièges
Internet requis au premier lancement ; 16 Go de RAM et 5 Go de disque pour les modèles locaux, 4 Go en mode distant.

## Ce que ce n'est pas
Pas un produit stabilisé : le README annonce une alpha précoce où des choses peuvent casser.
Pas un moteur de modèles en soi hors de l'option llama.cpp.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À surveiller : pratique pour tester des LLM locaux ou brancher un serveur d'équipe, mais l'état alpha interdit d'en dépendre.

