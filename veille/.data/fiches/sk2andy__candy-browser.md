---
schema: 1
depot: sk2andy/candy-browser
source_readme_sha: 7ccacf8d53578cdb
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence à vérifier, mainteneur unique]
verdict: surveiller
---

# sk2andy/candy-browser

> **Navigateur Android** à gestes, avec extensions Firefox et synchronisation d'onglets chiffrée auto-hébergée.

## Le problème
Les navigateurs mobiles limitent les extensions et synchronisent les onglets via le cloud d'un éditeur.

## Ce que ça fait vraiment
Utilise GeckoView (extensions signées Mozilla, uBlock Origin) ou Android System WebView au choix.
La logique et l'interface Compose sont partagées en Kotlin, avec une cible iOS sur WKWebView.
Candy Sync chiffre les onglets de bout en bout (Argon2id, AES-256-GCM) via un serveur Docker à héberger.

## Comment c'est branché
```mermaid
flowchart TD
  A1["app/src Android"] --> B1["shared/src"]
  A2["iosApp/CandyIos"] --> B1
  A1 --> A3["pocket-runtime/src"]
  A1 --> C2["sync/server"]
  C1["sync/extension"] --> C2
  C3["sync/protocol/openapi.yaml"] --> C2
```

## Essayer
```bash
cd sync/server
cp .env.example .env
docker compose pull candy-sync
docker compose up -d
```

## Coût et pièges
Android 12 minimum. La synchronisation exige ton propre serveur. La variante User CA permet à une autorité installée d'inspecter tout le trafic HTTPS.

## Ce que ce n'est pas
Pas un navigateur desktop : seules des extensions de synchronisation existent pour Chromium et Firefox. Des correctifs de stabilité sont annoncés. La licence a changé, avec des versions antérieures sous MPL.

## Alternatives
Aucune nommée dans le README.

## Pour toi
Surveiller : le protocole de synchronisation chiffrée est un exemple soigné à lire, sans rapport avec la data.

