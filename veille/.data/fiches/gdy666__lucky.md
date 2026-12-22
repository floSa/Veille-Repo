---
schema: 1
depot: gdy666/lucky
source_readme_sha: 6150ae5ed1017732
ecrite_le: 2026-12-22
nature: service
deploiement: docker
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [mainteneur unique]
verdict: ignorer
---

# gdy666/lucky

> **Boîte à outils réseau auto-hébergée avec interface web : redirection, DDNS, proxy, certificats.**

## Le problème
Exposer des services d'un réseau domestique demande d'assembler redirection de ports, DNS dynamique, proxy inverse et certificats.

## Ce que ça fait vraiment
Redirige IPv6 public vers IPv4 interne, met à jour le DNS chez de nombreux fournisseurs, fait proxy inverse, perce le NAT en STUN, réveille des machines, planifie des tâches, gère les certificats ACME et monte des stockages. Le backend est en Go, l'interface en Vue.

## Comment c'est branché
```mermaid
flowchart TD
  main["main.go"] --> cfg["config/config.go"]
  main --> web["web/web.go"]
  web --> vue["App.vue"]
  cfg --> pf["portforward.go"]
  cfg --> ddns["ddnscore.go"]
  cfg --> rp["reverseproxy.go"]
  safe["safe.go"] --> rp
```

## Essayer
```bash
docker run -d --name lucky --restart=always --net=host gdy666/lucky
docker run -d --name lucky --restart=always -p 16601:16601 gdy666/lucky
```

## Coût et pièges
Interface sur le port 16601 avec identifiant et mot de passe `666` par défaut : à changer aussitôt. Le README annonce que le code n'est publié que jusqu'à la version 1.4.10.

## Ce que ce n'est pas
Pas un logiciel ouvert au sens courant : les versions récentes sont fermées, malgré la licence MIT du dépôt. Les versions distribuées ne sont donc pas auditables.

## Alternatives
Aucune alternative nommée dans le README, hormis socat qu'il visait à remplacer.

## Pour toi
À ignorer pour un usage professionnel : un binaire fermé qui tient ton réseau et tes certificats est un risque de confiance.

