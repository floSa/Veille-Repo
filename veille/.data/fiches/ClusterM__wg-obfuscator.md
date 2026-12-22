---
schema: 1
depot: ClusterM/wg-obfuscator
source_readme_sha: 964fd41f41bee02a
ecrite_le: 2026-12-22
nature: outil
deploiement: binaire
prerequis: [service tiers]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence copyleft, mainteneur unique]
verdict: ignorer
---

# ClusterM/wg-obfuscator

> Brouilleur de trafic WireGuard pour réseaux qui bloquent ce protocole par inspection des paquets.

## Le problème
Certains fournisseurs ou États reconnaissent et bloquent WireGuard, ce qui coupe l'accès à son propre VPN.

## Ce que ça fait vraiment
Placé aux deux extrémités, il brouille les paquets UDP avec une clé partagée, ajoute du remplissage aux poignées de main et peut imiter le protocole STUN. Il gère plusieurs clients via une table NAT interne et tourne sur Linux, Windows, macOS, Docker, OpenWrt et MikroTik.

## Comment c'est branché
```mermaid
flowchart TD
  CFG["config.c"] --> MAIN["wg-obfuscator.c"]
  MAIN --> OBF["obfuscation.c"]
  MAIN --> MASK["masking.c"]
  MASK --> STUN["masking_stun.c"]
  MAIN --> LOG["logging.c"]
  DOCK["Dockerfile"] --> MAIN
```

## Essayer
```bash
--source-lport=3333 --target=example.com:19999 --key=your_secret_key
```
Le README documente des options et des fichiers de configuration ; la partie installation n'est pas dans l'extrait lu.

## Coût et pièges
Gratuit, GPL-3.0. Il faut son propre serveur WireGuard (par exemple un VPS) et l'outil des deux côtés. Attention aux boucles de routage avec `AllowedIPs = 0.0.0.0/0`.

## Ce que ce n'est pas
Ni un VPN ni un chiffrement fort : la clé sert à rendre le trafic méconnaissable. Inutilisable avec un VPN commercial tiers. La légalité dépend du pays.

## Alternatives
Aucune nommée dans le README ; WireGuard Obfuscator Easy n'est qu'un emballage avec interface web.

## Pour toi
À ignorer pour un profil data et MLOps : besoin réseau très spécifique, à ne sortir que si WireGuard est bloqué.

