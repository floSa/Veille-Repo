---
schema: 1
depot: linagora/tmail-flutter
source_readme_sha: 8674e32f2ea803ec
ecrite_le: 2026-12-22
nature: app
deploiement: docker
prerequis: [Docker, service tiers]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: [licence copyleft]
verdict: ignorer
---

# linagora/tmail-flutter

> **Client mail JMAP** pour mobile, tablette et web, pour utilisateurs et hébergeurs.

## Le problème
IMAP est verbeux, mal synchronisé et coûteux sur mobile.
Il faut un client adapté à JMAP.

## Ce que ça fait vraiment
Application Flutter pour Android, iOS et web, utilisable avec tout serveur JMAP.
Elle ajoute des fonctions propres au back-end Twake Mail.
Une image Docker web et un compose avec serveur de démonstration sont fournis.

## Comment c'est branché
```mermaid
flowchart TD
  M["lib/main.dart"] --> F["lib/features"]
  F --> CORE["core/lib"]
  F --> MOD["model/lib"]
  F --> FCM["fcm et scribe"]
  M --> IOS["ios"]
  M --> AND["android/app"]
  T["integration_test"] --> F
```

## Essayer
```bash
docker build -t tmail-web:latest .
docker run -d -ti -p 8080:80 --name web tmail-web:latest
docker compose up -d
```

## Coût et pièges
Il faut un serveur JMAP ; le compose de test exige de générer des clés JWT et contient des comptes de démonstration.
AGPL-3.0 ; 367 tickets ouverts.

## Ce que ce n'est pas
Ce n'est pas un serveur mail.
Ce n'est pas un client IMAP.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer : messagerie, sans lien avec la data, sauf besoin explicite d'un client JMAP.

