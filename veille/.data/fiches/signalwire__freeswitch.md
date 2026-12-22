---
schema: 1
depot: signalwire/freeswitch
source_readme_sha: ae4e46ac6054fdae
ecrite_le: 2026-12-22
nature: service
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: [licence à vérifier]
verdict: ignorer
---

# signalwire/freeswitch

> **Commutateur téléphonique logiciel** pour bâtir des services de voix sur IP.

## Le problème
Les commutateurs télécom propriétaires sont coûteux et figés.

## Ce que ça fait vraiment
Un cœur gère sessions, médias et événements ; des modules chargeables apportent SIP, codecs, conférence, messagerie vocale.
Configuration en XML, scripts en Lua ou Python, contrôle externe par l'Event Socket.
`mod_signalwire` permet l'appairage avec le cloud SignalWire.

## Comment c'est branché
```mermaid
flowchart TD
  core["switch_core.c"] --> loader["switch_loadable_module.c"]
  loader --> sofia["mod_sofia.c"]
  loader --> conf["mod_conference.c"]
  loader --> lua["mod_lua.cpp"]
  loader --> sock["mod_event_socket.c"]
  esl["libs/esl"] --> sock
```

## Essayer
Aucune commande documentée dans le README : il renvoie à des tutoriels et à des Dockerfiles d'exemple.

## Coût et pièges
Le logiciel est gratuit, mais lignes et services SIP se paient. Compilation lourde ; support commercial proposé.

## Ce que ce n'est pas
Ce n'est pas un standard téléphonique prêt à l'emploi.
Le lien avec SignalWire est facultatif mais mis en avant par son sponsor.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer sauf projet d'agent vocal relié au réseau téléphonique, où il servirait de passerelle SIP.

