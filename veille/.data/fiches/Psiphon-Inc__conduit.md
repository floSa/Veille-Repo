---
schema: 1
depot: Psiphon-Inc/conduit
source_readme_sha: 78ac13032b3a3c99
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [service tiers]
cout: gratuit
maturite: utilisable
gouvernance: entreprise
alertes: [licence copyleft, dépend d'un SaaS]
verdict: ignorer
---

# Psiphon-Inc/conduit

> **Relais volontaire** Psiphon, mobile et CLI, pour aider des internautes censurés à se connecter.

## Le problème
Les personnes soumises à la censure ont besoin de points de passage, fournis par des volontaires.

## Ce que ça fait vraiment
Fait tourner l'inproxy de psiphon-tunnel-core sur Android, Mac ou en ligne de commande.
L'application React Native (Expo) appelle un module natif, configuré par `app.json` et des plugins.
Un CLI séparé dans `cli/` propose la même fonction.

## Comment c'est branché
```mermaid
flowchart TD
  A["src/entrypoint.js"] --> B["src/app"]
  B --> C["src/components"]
  B --> D["modules/expo-psiphon-tunnel-core"]
  E["app.json"] --> F["plugins withConduitAndroid"]
  F --> D
  G["cli/cmd et cli/internal"] --> D
```

## Essayer
```bash
npm install
npm run android
```

## Coût et pièges
Le développement exige un fichier de configuration Psiphon, à demander par courriel, et Git LFS.
Relayer consomme de la bande passante ; l'app iOS n'est pas publiée.

## Ce que ce n'est pas
Ce n'est pas un VPN pour toi : tu fournis le relais à d'autres.
Il ne fonctionne pas sans le réseau Psiphon.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer pour la veille métier, car c'est un engagement citoyen sans apport data ou IA.

