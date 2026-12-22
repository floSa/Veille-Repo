---
schema: 1
depot: daeuniverse/dae
source_readme_sha: 12cffa19ad9c420a
ecrite_le: 2026-12-22
nature: outil
deploiement: binaire
prerequis: [service tiers]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: [licence copyleft]
verdict: ignorer
---

# daeuniverse/dae

> **Proxy transparent Linux** utilisant eBPF pour séparer trafic direct et trafic relayé.

## Le problème
Un proxy transparent classique fait passer tout le trafic par l'application, même celui qui devrait sortir en direct. Cela coûte des ressources.

## Ce que ça fait vraiment
Intercepte les paquets avec des programmes eBPF dans le noyau et laisse le trafic direct sans passer par le proxy. Répartit selon le processus, l'adresse MAC, ou des règles inversées. Choisit automatiquement le meilleur nœud d'après la latence, et gère une résolution DNS avancée.

## Comment c'est branché
```mermaid
flowchart TD
  MAIN["main.go"] --> CMD["cmd/cmd.go"]
  CMD --> CFG["config et pkg/config_parser"]
  CMD --> CTRL["control plane"]
  CTRL --> KERN["control/kern/tproxy.c eBPF"]
  CTRL --> ROUT["component/routing"]
  CTRL --> DNS["component/dns"]
  ROUT --> OUT["component/outbound"]
```

## Essayer
Aucune commande documentée dans le README, qui renvoie au guide de démarrage rapide.

## Coût et pièges
Gratuit, mais il faut un serveur relais à soi ou loué. Le trafic direct réel exige le transfert IP. Si un serveur UDP tourne sur la même machine, il faut une règle `must_direct`.

## Ce que ce n'est pas
Ce n'est pas un VPN ni un fournisseur de nœuds. Il ne fonctionne que sur Linux, et la configuration du routage et du DNS demande de comprendre le réseau.

## Alternatives
Aucune nommée comme remplaçante ; le README dit succéder à v2rayA.

## Pour toi
Sans lien avec un métier data ou IA : c'est de l'infrastructure réseau personnelle, à laisser sauf besoin précis de routage.

