---
schema: 1
depot: 521xueweihan/GitHub520
source_readme_sha: fc5a3c4c3ff43907
ecrite_le: 2026-12-22
nature: dataset
deploiement: rien à installer
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence non déclarée, mainteneur unique]
verdict: ignorer
---

# 521xueweihan/GitHub520

> **Fichier** hosts actualisé automatiquement pour améliorer l'accès à GitHub depuis certains réseaux.

## Le problème
Sur certains réseaux, GitHub est lent et ses images ne s'affichent pas.

## Ce que ça fait vraiment
Des scripts Python résolvent les IP des domaines GitHub et publient `hosts` et `hosts.json`.
On copie le contenu dans le fichier hosts, ou on s'abonne via SwitchHosts ou AdGuard.

## Comment c'est branché
```mermaid
flowchart TD
  C["common.py"] --> F["fetch_ips.py"]
  F --> U["update_ips.py"]
  U --> H["hosts"]
  U --> J["hosts.json"]
  T["README_template.md"] --> R["README.md"]
```

## Essayer
```bash
sudo sh -c 'sed -i "/# GitHub520 Host Start/Q" /etc/hosts && curl https://raw.hellogithub.com/hosts >> /etc/hosts'
```

## Coût et pièges
Modifie `/etc/hosts` avec les droits root à partir d'un serveur tiers : risque de redirection.
Le README annonce une échéance serveur au 31/12/2026.

## Ce que ce n'est pas
Pas un VPN ni un proxy ; le projet se dit encore en test.
Sans licence déclarée.

## Alternatives
- SwitchHosts : outil recommandé pour gérer le fichier.

## Pour toi
Confier son `/etc/hosts` à un tiers n'est pas justifié sans blocage réel de GitHub.

