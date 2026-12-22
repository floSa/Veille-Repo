---
schema: 1
depot: sartoopjj/thefeed
source_readme_sha: e3fa7bf82a096e92
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [service tiers]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [mainteneur unique]
verdict: ignorer
---

# sartoopjj/thefeed

> **Lecteur de flux et messagerie** par requêtes DNS, pour les réseaux censurés où seul le DNS passe.

## Le problème
Quand un réseau bloque le web, on ne peut plus lire Telegram ni X, ni écrire à ses proches.

## Ce que ça fait vraiment
Un serveur hors censure récupère les canaux Telegram et des comptes X et répond par des enregistrements DNS TXT chiffrés en AES-256.
Le client, à interface web, interroge des résolveurs, les teste et les classe. Une messagerie chiffrée de bout en bout est optionnelle, et un relais GitHub sert les gros médias.

## Comment c'est branché
```mermaid
flowchart TD
  WB["web.go"] --> FE["fetcher.go"]
  FE --> RS["resolver.go"]
  RS --> SD["server/dns.go"]
  SS["server.go"] --> TG["telegram.go"]
  SS --> XP["xpublic.go"]
  SS --> SD
```

## Essayer
```bash
cp .env.example .env && nano .env
docker compose up -d
docker compose logs -f
make build
```

## Coût et pièges
Le serveur demande un domaine, une délégation NS et le port UDP 53 ouvert.
La partie X est cassée (Nitter archivé), et le dépôt relais GitHub grossit sans fin.

## Ce que ce n'est pas
Ce n'est pas un tunnel Internet généraliste : il sert des flux et une messagerie, à faible débit.
Quiconque a la phrase secrète lit les messages des canaux.

## Alternatives
Non documenté : le README ne nomme aucun concurrent.

## Pour toi
À ignorer hors besoin d'accès sous censure, car le sujet est éloigné de la data ; la compression et le protocole DNS restent une lecture technique intéressante.

