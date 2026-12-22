---
schema: 1
depot: stalwartlabs/stalwart
source_readme_sha: 69b580d7dd97f114
ecrite_le: 2026-12-22
nature: service
deploiement: docker
prerequis: [Docker]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: [licence non déclarée]
verdict: surveiller
---

# stalwartlabs/stalwart

> **Serveur de courriel et de collaboration** en Rust, pour qui héberge sa messagerie.

## Le problème
Assembler SMTP, IMAP, antispam, calendriers et contacts demande plusieurs logiciels à maintenir.

## Ce que ça fait vraiment
Un serveur unique expose JMAP, IMAP, POP3, SMTP, CalDAV, CardDAV et WebDAV.
Il vérifie DKIM, SPF et DMARC, filtre le spam, éventuellement avec un LLM.
Le stockage est interchangeable et une interface web administre le tout.

## Comment c'est branché
```mermaid
flowchart TD
  MAIN["main.rs"] --> BOOT["boot.rs"]
  BOOT --> SMTP["smtp inbound"]
  BOOT --> IMAP["imap session"]
  SMTP --> SPAM["spam-filter"]
  SPAM --> ING["ingest.rs"]
  IMAP --> ING
  ING --> STORE["store.rs"]
```

## Essayer
Aucune commande dans le README ; il renvoie aux guides Linux, Windows et Docker sur stalw.art/docs.

## Coût et pièges
Il faut un domaine et un réglage DNS soigné. La licence n'est pas identifiée dans le catalogue malgré la mention « open-source ».

## Ce que ce n'est pas
Pas un webmail grand public clé en main.
Héberger sa messagerie reste une charge d'exploitation.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
Surveiller : intéressant pour une infra auto-hébergée, mais clarifier la licence avant tout usage.

