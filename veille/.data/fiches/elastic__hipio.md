---
schema: 1
depot: elastic/hipio
source_readme_sha: f0b671b21c68b67c
ecrite_le: 2026-12-22
nature: service
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: entreprise
alertes: [archivé, dernier commit ancien]
verdict: ignorer
---

# elastic/hipio

> **Serveur DNS générique** qui résout tout nom contenant une adresse IP vers cette adresse.

## Le problème
Tester des services avec des noms d'hôte variés oblige à gérer des entrées DNS.

## Ce que ça fait vraiment
`anything.IP.domaine` renvoie l'IP écrite dans le nom.
Autonome, sans PowerDNS, avec enregistrements A, NS et SOA configurables.
Journalise chaque requête en lignes JSON.

## Comment c'est branché
```mermaid
flowchart TD
M["app/Main.hs"] --> L["src/Lib.hs"]
L --> P["src/Parse.hs"]
T["test/ParseSpec.hs"] --> P
CB["hipio.cabal"] --> M
S["stack.yaml"] --> CB
```

## Essayer
```bash
hipio DOMAIN [PORT] [-a RECORD] [--ns RECORD] --soa-email EMAIL
```

## Coût et pièges
Chaîne Haskell pour compiler ; il faut déléguer un domaine et ouvrir le port 53.
Archivé depuis son dernier push de février 2025.

## Ce que ce n'est pas
Pas un serveur DNS généraliste.
Plus maintenu.

## Alternatives
- xip.io et nip.io : services hébergés équivalents, sans rien à exploiter.

## Pour toi
Ignorer : dépôt archivé, et nip.io couvre le besoin sans serveur.

