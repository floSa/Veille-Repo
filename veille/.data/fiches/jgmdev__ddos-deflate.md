---
schema: 1
depot: jgmdev/ddos-deflate
source_readme_sha: 230f2092dd8c9daf
ecrite_le: 2026-12-22
nature: outil
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: [licence à vérifier, dernier commit ancien, mainteneur unique]
verdict: ignorer
---

# jgmdev/ddos-deflate

> **Script bash** qui bannit au pare-feu les adresses ouvrant trop de connexions sur un serveur.

## Le problème
Un petit serveur peut être saturé par des connexions massives venant de quelques adresses.

## Ce que ça fait vraiment
Il compte les connexions par adresse avec `ss` et bloque au-delà d'un seuil via iptables, ipfw, APF ou CSF.
Listes blanches d'adresses et d'hôtes, déblocage automatique après 600 secondes par défaut, alertes par courriel.
Il tourne en démon ou en tâche cron.

## Comment c'est branché
```mermaid
flowchart TD
  I1["install.sh"] --> S1["ddos.sh"]
  S2["ddos.service"] --> S1
  C1["ddos.conf"] --> S1
  C2["ignore.ip.list"] --> S1
  C3["ignore.host.list"] --> S1
  S1 --> S4["ddos.logrotate"]
```

## Essayer
```bash
wget https://github.com/jgmdev/ddos-deflate/archive/master.zip -O ddos.zip
unzip ddos.zip
cd ddos-deflate-master
./install.sh
```

## Coût et pièges
Root obligatoire. Un seuil mal réglé ou une liste blanche oubliée peut te couper l'accès au serveur.
Dépendances à installer à la main sur certaines distributions.

## Ce que ce n'est pas
Ce n'est pas une protection contre les attaques volumétriques qui saturent la liaison.
Le dépôt n'a plus bougé depuis 2021.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer, car il est ancien et un pare-feu géré ou un proxy protège mieux un service d'inférence.

