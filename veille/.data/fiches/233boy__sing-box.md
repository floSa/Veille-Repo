---
schema: 1
depot: 233boy/sing-box
source_readme_sha: 6bbc27882fb8e0e9
ecrite_le: 2026-12-22
nature: outil
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence copyleft, mainteneur unique]
verdict: ignorer
---

# 233boy/sing-box

> **Script d'installation et de gestion** du proxy sing-box, pour qui administre son propre serveur.

## Le problème
Configurer sing-box à la main, protocole par protocole, avec TLS et service système, est fastidieux.

## Ce que ça fait vraiment
Installe le binaire et le service systemd, puis ajoute, change, consulte ou supprime des configurations (VLESS-REALITY par défaut, TUIC, Trojan, Hysteria2, Shadowsocks 2022, VMess). Plusieurs configurations tournent ensemble, avec TLS automatique par Caddy et activation de BBR.

## Comment c'est branché
```mermaid
flowchart TD
  inst["install.sh"] --> dl["src/download.sh"]
  inst --> sysd["src/systemd.sh"]
  cmd["sing-box.sh"] --> core["src/core.sh"]
  core --> caddy["src/caddy.sh"]
  core --> dns["src/dns.sh"]
  cmd --> bbr["src/bbr.sh"]
```

## Essayer
```bash
sing-box help
sing-box add
sing-box info
```
La commande d'installation n'est pas dans le README ; elle renvoie à la documentation en ligne.

## Coût et pièges
Gratuit, mais il faut un serveur à ta charge et parfois un domaine. `del` et `ddel` suppriment sans confirmation.

## Ce que ce n'est pas
Pas sing-box lui-même : c'est une surcouche shell. Documentation en chinois. Vérifier la légalité des proxys dans ton pays.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer : hors data et IA, et un script tiers exécuté en root demande relecture avant tout usage.

