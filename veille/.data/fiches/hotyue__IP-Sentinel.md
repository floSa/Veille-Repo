---
schema: 1
depot: hotyue/IP-Sentinel
source_readme_sha: d1a938f3942927f8
ecrite_le: 2026-12-22
nature: outil
deploiement: autre
prerequis: [service tiers]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence copyleft, dépend d'un SaaS, télémétrie]
verdict: ignorer
---

# hotyue/IP-Sentinel

> **Agents shell et Python** qui simulent une navigation locale pour corriger la géolocalisation d'un VPS.

## Le problème
Des bases comme celle de Google placent parfois une IP de serveur dans le mauvais pays.
Cela restreint des services selon la région.

## Ce que ça fait vraiment
Chaque VPS exécute périodiquement des modules (Google, confiance, qualité) nourris par `data/map.json` et des mots-clés régionaux.
Les agents rapportent à un bot Telegram maître, avec base SQLite, qui peut les piloter à distance et les mettre à jour.
Les requêtes sont signées en HMAC.

## Comment c'est branché
```mermaid
flowchart TD
  I["install.sh"] --> D["core/agent_daemon.sh"]
  D --> R["core/runner.sh"]
  M["data/map.json"] --> R
  R --> G["core/mod_google.sh"]
  R --> T["core/tg_report.sh"]
  T --> B["master/tg_master.sh"]
```

## Essayer
```bash
bash -c "$(curl -fsSL https://raw.githubusercontent.com/hotyue/IP-Sentinel/main/master/install_master.sh)"
bash -c "$(curl -fsSL https://raw.githubusercontent.com/hotyue/IP-Sentinel/main/install.sh)"
```

## Coût et pièges
Il faut des VPS et un bot Telegram ; l'installation exécute un script distant et touche au pare-feu.
Le mode public confie le pilotage au bot de l'auteur, et un dossier `telemetry/` compte les installations.

## Ce que ce n'est pas
Ce n'est pas un VPN et le résultat sur la géolocalisation n'est pas garanti.
Le trafic simulé peut enfreindre les conditions des services visés, ce que le README reconnaît en avertissement.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer : exécuter un script distant avec pilotage à distance sur tes serveurs est un risque sans bénéfice pour un usage data.

