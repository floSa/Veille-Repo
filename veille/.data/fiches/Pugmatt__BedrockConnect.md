---
schema: 1
depot: Pugmatt/BedrockConnect
source_readme_sha: 00c0051686da20c2
ecrite_le: 2026-12-22
nature: service
deploiement: docker
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: [licence copyleft, mainteneur unique]
verdict: ignorer
---

# Pugmatt/BedrockConnect

> **Liste de serveurs Minecraft Bedrock** pour joueurs sur console sans liste native.

## Le problème
Les consoles ne permettent pas d'ajouter des serveurs tiers dans le jeu.

## Ce que ça fait vraiment
Affiche une liste de serveurs dans le jeu, puis transfère le joueur vers le serveur choisi.
Un DNS personnalisé redirige les domaines des serveurs vedettes vers l'instance.
S'héberge en Java ou Docker.

## Comment c'est branché
```mermaid
flowchart TD
  POM["pom.xml"] --> SRC["serverlist-server/src"]
  SRC --> DF["Dockerfile"]
  DF --> BC["docker/bedrockconnect"]
  DC["docker-compose.yml"] --> BC
  DC --> B9["docker/bind9 DNS"]
```

## Essayer
```bash
java -jar BedrockConnect-1.0-SNAPSHOT.jar
docker run -p 19132:19132/udp -p 19132:19132/tcp pugmatt/bedrock-connect
```

## Coût et pièges
Java 17 requis. La méthode DNS confie la résolution de la console à un tiers ; les bots publics « Add Friend » sont désactivés.

## Ce que ce n'est pas
Pas un serveur de jeu : il ne fait que rediriger.
Les instances publiques ne partagent pas leur base de joueurs.

## Alternatives
MCXboxBroadcast : méthode de connexion complémentaire via le menu Amis.

## Pour toi
À ignorer : loisir sur console, sans lien avec la data.

