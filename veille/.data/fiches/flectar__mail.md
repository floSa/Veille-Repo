---
schema: 1
depot: flectar/mail
source_readme_sha: 535764aa67a0516d
ecrite_le: 2026-12-19
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: expérimental
gouvernance: communauté
alertes: [licence copyleft]
verdict: ignorer
---

# flectar/mail

> Client de messagerie natif en Rust pour mail, agendas et contacts, léger en mémoire.

## Le problème
Les clients de messagerie sont souvent des navigateurs emballés, lents et gourmands en mémoire.

## Ce que ça fait vraiment
Client multiplateforme (Linux, Windows, macOS, Android, iOS en sideload) pour IMAP, POP3, SMTP, JMAP, CalDAV et CardDAV, Gmail et Microsoft 365. Rend le HTML des mails avec Blitz, un moteur Rust, sans WebView ni scripts. Le README annonce environ 18 Mio de mémoire privée au repos contre 244 Mio pour Thunderbird (mesures des auteurs).

## Comment c'est branché
Schéma simplifié d'après la fiche, sans diagramme fourni.
```mermaid
flowchart LR
  UI["Interface native Rust"] --> SYNC["Synchronisation locale"]
  SYNC --> ACC["IMAP, POP3, JMAP, CalDAV, CardDAV"]
  UI --> BL["Rendu HTML Blitz"]
  SYNC --> DB[("Données locales hors ligne")]
```

## Essayer
```bash
cargo run --bin flectar-mail
```
Les paquets sont sur GitHub Releases.

## Coût et pièges
Gratuit. Versions préliminaires non stables : Windows non signé, macOS signé ad hoc sans notarisation. Pas de connexion Gmail intégrée tant que la vérification Google (évaluation de sécurité annuelle payante) n'est pas financée.

## Ce que ce n'est pas
Pas encore un client de remplacement fiable : le rendu HTML est expérimental et certains mails complexes s'affichent mal. Licence AGPL.

## Alternatives
Thunderbird : cité dans le comparatif, plus mûr mais plus lourd en mémoire.

## Pour toi
À ignorer pour un profil data, IA ou MLOps : client mail en préversion, sans lien avec ton métier.

