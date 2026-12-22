---
schema: 1
depot: the-tcpdump-group/libpcap
source_readme_sha: 48d7f5ede15e5d9b
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [licence à vérifier]
verdict: surveiller
---

# the-tcpdump-group/libpcap

> Bibliothèque C portable de capture de paquets, pour outils réseau et supervision.

## Le problème
Chaque système expose sa propre interface de capture, ce qui oblige à réécrire ce code par plateforme.

## Ce que ça fait vraiment
Elle offre une API unique pour capturer des paquets en espace utilisateur.
Les filtres texte sont compilés en BPF puis évalués par la bibliothèque ou le noyau.
Elle lit et écrit des fichiers de capture pcap et pcapng.
La capture distante passe par rpcapd.

## Comment c'est branché
```mermaid
flowchart TD
  pc["pcap.c"] --> lin["pcap-linux.c"]
  pc --> bpf["pcap-bpf.c"]
  sc["scanner.l"] --> gr["grammar.y.in"]
  gr --> gen["gencode.c"]
  gen --> opt["optimize.c"]
  pc --> sv["savefile.c"]
```

## Essayer
Aucune commande de compilation dans le README, qui renvoie au dossier de documentation.

## Coût et pièges
Gratuit ; la capture demande en général des droits élevés, et la licence est à vérifier dans le dépôt.

## Ce que ce n'est pas
Pas un analyseur de protocoles ni une interface graphique.
C'est une couche basse en C.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À surveiller comme fondation connue : utile si tu construis une collecte de trafic pour de la détection d'anomalies, inutile autrement.

