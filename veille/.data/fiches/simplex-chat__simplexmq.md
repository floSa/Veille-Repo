---
schema: 1
depot: simplex-chat/simplexmq
source_readme_sha: 9b1b1be2e0d2ad3e
ecrite_le: 2026-12-22
nature: service
deploiement: docker
prerequis: [Docker]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: [licence copyleft]
verdict: ignorer
---

# simplex-chat/simplexmq

> **Courtier de messages à files unidirectionnelles**, base des serveurs relais de SimpleX Chat.

## Le problème
Une messagerie classique repose sur des identifiants qui permettent de relier les correspondants.

## Ce que ça fait vraiment
Un serveur SMP gère des files à sens unique ; un agent compose des connexions duplex sur plusieurs serveurs.
Le dépôt fournit aussi la bibliothèque cliente Haskell et un serveur de fichiers XFTP.
La persistance est en mémoire, avec un journal optionnel des files.

## Comment c'est branché
```mermaid
flowchart TD
  Apps["Applications"] --> Client["SMP Client Library"]
  Client --> Agent["SMP Agent"]
  Agent --> SMP["SMP Server"]
  Agent --> XFTP["XFTP Server"]
  SMP --> QS["Queue Store"]
  SMP --> MS["Message Store"]
  XFTP --> FS["stockage de fichiers"]
```

## Essayer
```bash
mkdir -p $HOME/simplex/{xftp,smp}/{config,logs} && mkdir -p $HOME/simplex/xftp/files
docker run -d -e "ADDR=your_ip_or_domain" -p 5223:5223 -v $HOME/simplex/smp/config:/etc/opt/simplex:z -v $HOME/simplex/smp/logs:/var/opt/simplex:z simplexchat/smp-server:latest
```

## Coût et pièges
Un hébergement à ta charge. Retirer la clé privée du certificat CA du serveur.
Avec un arrêt par SIGTERM, les messages non livrés ne sont pas sauvés, selon le README.

## Ce que ce n'est pas
Ce n'est pas un courtier pour pipelines de données, à la manière d'une file applicative classique.
Ce n'est pas l'application de messagerie elle-même.

## Alternatives
Aucune nommée comme remplacement ; Redis n'est cité que pour l'inspiration du protocole.

## Pour toi
À ignorer, car son usage est la messagerie privée et non l'échange de données entre services ML.

