---
schema: 1
depot: mjl-/mox
source_readme_sha: 942fecefcda12418
ecrite_le: 2026-12-22
nature: service
deploiement: binaire
prerequis: [service tiers]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [mainteneur unique]
verdict: surveiller
---

# mjl-/mox

> **Serveur de courriel** complet en Go, pour auto-héberger son domaine avec peu de maintenance.

## Le problème
Monter un serveur mail impose d'assembler SMTP, IMAP, SPF/DKIM/DMARC et antispam.
La complexité pousse vers les grands fournisseurs.

## Ce que ça fait vraiment
Réunit SMTP, IMAP4, webmail, administration web, ACME, DANE et MTA-STS.
Filtre le spam par apprentissage bayésien et réputation par utilisateur.
Offre une API HTTP/JSON, des webhooks et des métriques Prometheus.

## Comment c'est branché
```mermaid
flowchart TD
  M["serve.go"] --> S["smtpserver/"]
  M --> I["imapserver/"]
  S --> J["junk/"]
  S --> ST["store/"]
  I --> ST
  ST --> Q["queue/"]
  Q --> C["smtpclient/"]
```

## Essayer
```bash
GOBIN=$PWD CGO_ENABLED=0 go install github.com/mjl-/mox@latest
./mox quickstart you@example.com
```

## Coût et pièges
Gratuit, MIT, mais machine dédiée, domaine, enregistrements DNS et IP de bonne réputation nécessaires. Go 1.24 pour compiler.

## Ce que ce n'est pas
Pas de MX de secours ni d'accès aux boîtes par le système de fichiers.
Jeune : des bugs sont à attendre ; Windows ne sert pas le mode serveur.

## Alternatives
non documenté dans le README.

## Pour toi
À surveiller : `mox localserve` sert à tester localement un envoi de courriels d'alerte sans monter un serveur.

