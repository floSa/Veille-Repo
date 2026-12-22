---
schema: 1
depot: jesusprubio/up
source_readme_sha: 39b7127ab826fa2b
ecrite_le: 2026-12-22
nature: outil
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [mainteneur unique, matière insuffisante]
verdict: ignorer
---

# jesusprubio/up

> **Commande Go** qui diagnostique la connexion Internet par protocoles sur des serveurs publics.

## Le problème
Quand « Internet ne marche pas », savoir quel protocole échoue demande plusieurs commandes.

## Ce que ça fait vraiment
Teste chaque protocole contre un serveur public choisi au hasard, ou une cible donnée, en répétant si demandé.
Un rapport et des conseils de dépannage sont produits d'après le code.

## Comment c'est branché
```mermaid
flowchart TD
  MAIN["main.go"] --> OPT["options.go"]
  OPT --> PROTO["protocol.go"]
  PROTO --> SRV["servers.go"]
  SRV --> PROBE["probe.go"]
  PROBE --> REP["report.go"]
  REP --> GUIDE["guide.go"]
```

## Essayer
```bash
go install -ldflags="-s -w" -v github.com/jesusprubio/up@latest
up
up -p http -c 3
up -p http -tg example.com
```

## Coût et pièges
Gratuit. `latest` installe la version de développement ; préférer un binaire des releases.

## Ce que ce n'est pas
Pas une supervision continue ni un outil de mesure de débit.

## Alternatives
- Aucune citée dans le README.

## Pour toi
Ignorer : petit utilitaire réseau que ping et curl couvrent pour tes besoins courants.

