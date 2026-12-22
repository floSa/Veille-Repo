---
schema: 1
depot: modstart-lib/linkandroid
source_readme_sha: 3c2bcaf27878f1c4
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: entreprise
alertes: []
verdict: surveiller
---

# modstart-lib/linkandroid

> **Application de bureau** pour piloter des téléphones Android depuis un ordinateur, avec scripts et API.

## Le problème
Manipuler plusieurs appareils via adb et scrcpy en ligne de commande est fastidieux.

## Ce que ça fait vraiment
Connexion USB ou sans fil, recopie d'écran avec contrôle, captures, enregistrement, fichiers et applications.
Scripts Python planifiés par cron sur plusieurs appareils.
API REST sur le port 53070 avec jeton, et ligne de commande.
Connexion à de nombreux fournisseurs de modèles pour aider à écrire les scripts.

## Comment c'est branché
```mermaid
flowchart TD
  UI["src/pages"] --> PRE["electron/preload"]
  PRE --> MAIN["electron/main"]
  MAIN --> ADB["mapi adb et scrcpy"]
  MAIN --> SCH["mapi/task/scheduler.ts"]
  SCH --> PY["env/task/lib/la"]
  CLI["cli/main.go"] --> API["mapi/httpserver"]
  API --> SCH
```

## Essayer
```bash
git clone https://github.com/modstart-lib/linkandroid.git
cd linkandroid
npm install
npm run dev
```

## Coût et pièges
Gratuit. Les fonctions IA demandent ta propre clé d'API, sauf modèle local Ollama.
Le développement n'est testé qu'avec Node 20, et la documentation est en chinois.

## Ce que ce n'est pas
Ce n'est pas un cadre de test mobile avec assertions documentées.
Ce n'est pas utilisable sans appareil Android avec débogage activé.

## Alternatives
Aucune nommée dans le README, qui cite scrcpy comme moteur sous-jacent.

## Pour toi
À surveiller pour automatiser des essais sur téléphones réels, par exemple tester un modèle embarqué.

