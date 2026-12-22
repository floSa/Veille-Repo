---
schema: 1
depot: ruby/net-imap
source_readme_sha: c33b23e06b620f4c
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [licence à vérifier]
verdict: surveiller
---

# ruby/net-imap

> **Client IMAP** officiel en Ruby, pour lire, chercher et déplacer des mails par programme.

## Le problème
Parler IMAP à la main impose de gérer commandes, réponses complexes et authentification.

## Ce que ça fait vraiment
Envoie les commandes, lit les réponses et les transforme en structures typées.
Gère TLS, les mécanismes SASL (dont OAuth2) et les extensions du protocole.
Testé contre un faux serveur.

## Comment c'est branché
```mermaid
flowchart TD
  imap["imap.rb"] --> cfg["imap/config.rb"]
  imap --> rr["response_reader.rb"]
  rr --> rp["response_parser.rb"]
  rp --> rd["response_data.rb"]
  imap --> sasl["sasl.rb"]
  sasl --> auth["sasl/ scram plain"]
  tst["test fake_server"] --> imap
```

## Essayer
```bash
gem install net-imap
bin/setup
bin/test
```

## Coût et pièges
Gratuit, besoin de Ruby. La licence n'est pas identifiée par GitHub. Un `expunge` sans UIDPLUS peut effacer d'autres messages marqués.

## Ce que ce n'est pas
Ce n'est pas un client de messagerie ni un envoi SMTP.
Il ne gère pas pour vous le renouvellement des jetons OAuth2.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À surveiller seulement si tu as des scripts Ruby d'ingestion de mails ; en Python, il existe d'autres voies.

