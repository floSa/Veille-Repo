---
schema: 1
depot: pymumu/smartdns
source_readme_sha: 88c6e685d8a3abe6
ecrite_le: 2026-12-22
nature: service
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: [licence copyleft]
verdict: ignorer
---

# pymumu/smartdns

> **Serveur DNS local** qui renvoie l'adresse la plus rapide parmi plusieurs résolveurs.

## Le problème
Un résolveur unique peut donner une adresse lointaine et lente, ou tomber en panne.

## Ce que ça fait vraiment
Interroge en parallèle plusieurs serveurs amont, mesure les adresses reçues et renvoie la plus rapide.
Gère UDP, TCP, DOT, DOH, DOQ et DOH3, avec cache.
Permet des règles par domaine et par client, et le blocage de publicités.
Tourne sur Linux, OpenWrt, routeurs Asus et Windows.

## Comment c'est branché
```mermaid
flowchart TD
  conf["smartdns.conf"] --> dc["dns_conf/dns_conf.c"]
  dc --> server["dns_server/dns_server.c"]
  server --> cache["dns_cache.c"]
  server --> client["dns_client/dns_client.c"]
  server --> speed["dns_server/speed_check.c"]
  speed --> ping["fast_ping/fast_ping.c"]
```

## Essayer
Aucune commande d'installation dans le README. Il cite le script `package/build-pkg.sh` et le site pymumu.github.io/smartdns.

## Coût et pièges
Gratuit, GPL-3.0. README en chinois malgré le lien « English ».
Devenir le DNS du réseau en fait un point de panne unique.

## Ce que ce n'est pas
Pas un VPN ni un proxy : seule la résolution de noms est concernée.
Le gain de vitesse montré est un exemple, pas une garantie.

## Alternatives
- DNSmasq : son mode all-servers est la comparaison du README ; SmartDNS choisit l'adresse la plus rapide.

## Pour toi
À ignorer : outil de réseau domestique ou de routeur, sans apport pour un travail data, IA ou MLOps.

