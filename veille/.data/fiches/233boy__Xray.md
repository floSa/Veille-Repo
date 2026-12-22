---
schema: 1
depot: 233boy/Xray
source_readme_sha: 6c3cfc335273f0d4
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

# 233boy/Xray

> **Script d'installation et de gestion d'un serveur proxy Xray, pour administrateurs de VPS.**

## Le problème
Configurer Xray à la main, avec TLS et plusieurs protocoles, est fastidieux.
Les erreurs de fichiers JSON sont fréquentes.

## Ce que ça fait vraiment
Un script installe le noyau et la commande `xray`.
Elle ajoute, modifie et supprime des configurations multiples (VLESS-REALITY par défaut, Trojan, VMess, Shadowsocks).
Elle gère systemd, Caddy, DNS et BBR.

## Comment c'est branché
```mermaid
flowchart TD
  ins["install.sh"] --> dl["src/download.sh"]
  ins --> init["src/init.sh"]
  init --> xr["xray.sh"]
  xr --> core["src/core.sh"]
  core --> caddy["src/caddy.sh"]
  xr --> sd["src/systemd.sh"]
```

## Essayer
```bash
xray help
```
La commande d'installation est sur un site externe.

## Coût et pièges
Il faut un serveur à ta charge ; `del` supprime sans confirmation.
L'usage d'un proxy peut être encadré par la loi ou par l'hébergeur.

## Ce que ce n'est pas
Ce n'est pas le noyau Xray.
Ce n'est pas un VPN clé en main ; la documentation est en chinois.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer : administration de proxy personnel, hors data / IA, avec un script exécuté en root depuis une source externe à auditer.

