---
schema: 1
depot: vysheng/tg
source_readme_sha: 72fef9dcd66ec434
ecrite_le: 2026-12-22
nature: outil
deploiement: compilation
prerequis: [compte à créer]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence copyleft, dernier commit ancien]
verdict: ignorer
---

# vysheng/tg

> **Un client Telegram en ligne de commande**, écrit en C, pour utilisateurs de terminal.

## Le problème
Envoyer ou lire des messages Telegram depuis un serveur ou un script demande un client sans interface graphique.

## Ce que ça fait vraiment
Interface readline avec complétion, messages, médias, groupes et discussions chiffrées.
Peut s'étendre par des ponts Lua et Python et produire du JSON.
`main.c` lance la boucle réseau (`loop.c`) qui parle au serveur avec la clé `tg-server.pub`.

## Comment c'est branché
```mermaid
flowchart TD
  main["main.c"] --> loop["loop.c"]
  key["tg-server.pub"] --> loop
  main --> iface["interface.c"]
  iface --> lua["lua-tg.c"]
  iface --> py["python-tg.c"]
  iface --> json["json-tg.c"]
```

## Essayer
```bash
git clone --recursive https://github.com/vysheng/tg.git && cd tg
./configure
make
bin/telegram-cli -k tg-server.pub
```

## Coût et pièges
Demande un compte Telegram et readline, OpenSSL, libconfig, Lua, Python et libjansson (certaines désactivables).
Dernier push en 2024 et 1 187 issues ouvertes : compatibilité actuelle incertaine, dépendances anciennes (Lua 5.2, libpython-dev).

## Ce que ce n'est pas
Ce n'est pas un client maintenu ni une bibliothèque de bots officielle.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer : projet à l'abandon de fait ; pour des notifications depuis un pipeline, l'API de bots Telegram est plus sûre.

