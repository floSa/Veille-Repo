---
schema: 1
depot: nelvko/clashctl
source_readme_sha: 7d054352a0a6be4b
ecrite_le: 2026-12-22
nature: outil
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [mainteneur unique]
verdict: ignorer
---

# nelvko/clashctl

> **Installe et pilote** le noyau proxy Mihomo sous Linux depuis le shell.

## Le problème
Installer Mihomo, son service système et ses abonnements à la main est répétitif.

## Ce que ça fait vraiment
`install.sh` dépose le noyau, le panneau web et le service (systemd ou OpenRC).
`clashctl` active le proxy du terminal, gère les abonnements, les nœuds, le mode TUN et les mises à jour.
Fonctionne en root ou en utilisateur simple, avec Bash, Zsh et Fish.

## Comment c'est branché
```mermaid
flowchart TD
  INST["install.sh"] --> SD["scripts/init/systemd.sh"]
  CTL["clashctl.sh"] --> ON["on.sh et off.sh"]
  CTL --> SUB["sub.sh"]
  ON --> SVC["lib/service.sh"]
  SUB --> CONV["lib/convert.sh"]
  SUB --> CFG["lib/config.sh"]
```

## Essayer
```bash
clashctl sub add --use "<订阅链接>"
clashctl on
curl -I https://www.google.com
```

## Coût et pièges
Gratuit, mais l'abonnement proxy est à ta charge. L'installation passe par `curl | bash` et un accélérateur GitHub tiers : relire avant d'exécuter. La désinstallation supprime les données.

## Ce que ce n'est pas
Ne fournit aucun serveur proxy.
Le README affiche des annonces de sponsors et rappelle de respecter la loi applicable ; documentation en chinois.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer : outil réseau personnel, hors sujet pour la data et le MLOps.

