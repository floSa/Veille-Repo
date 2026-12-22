---
schema: 1
depot: Finb/Bark
source_readme_sha: 46cdd86beb8cebdb
ecrite_le: 2026-12-22
nature: app
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: [mainteneur unique]
verdict: surveiller
---

# Finb/Bark

> **Application iOS** qui reçoit des notifications push envoyées par simple requête HTTP.

## Le problème
Être prévenu sur son téléphone de la fin d'un script demande sinon un service de messagerie.

## Ce que ça fait vraiment
On copie l'URL de test et on l'appelle en GET ou POST : la notification arrive via APNs.
Titre, groupe, icône, son, niveaux urgent ou critique, message chiffré.
Une extension traite puis stocke les messages dans Realm ; montre et widget les relisent.

## Comment c'est branché
```mermaid
flowchart TD
  S["Requête HTTP"] --> R["Serveur relais APNs"]
  R --> N["NotificationService.swift"]
  N --> P["Processor"]
  P --> DB["RealmConfiguration.swift"]
  W["Widget.swift"] --> DB
  VM["HomeViewModel.swift"] --> API["BarkApi.swift"]
```

## Essayer
```bash
curl "https://api.day.app/yourkey/url?url=https://www.google.com"
```
URL reprise des exemples du README ; la clé vient de l'application.

## Coût et pièges
iPhone requis. Par défaut le message transite par le serveur public : auto-héberger ou chiffrer pour du sensible.

## Ce que ce n'est pas
Pas d'application Android ici, ni une supervision avec escalade ou accusés.

## Alternatives
Aucune nommée dans le README.

## Pour toi
Surveiller : pratique pour signaler la fin d'un entraînement ou un échec de pipeline, si tu es sur iPhone.

