---
schema: 1
depot: RayWangQvQ/BiliBiliToolPro
source_readme_sha: 1a9cff396ea3b313
ecrite_le: 2026-12-22
nature: app
deploiement: docker
prerequis: [compte à créer, service tiers]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence copyleft, dépend d'un SaaS, mainteneur unique]
verdict: ignorer
---

# RayWangQvQ/BiliBiliToolPro

> **Automate de tâches quotidiennes Bilibili sur plusieurs comptes, avec panneau web ou console.**

## Le problème
Les activités quotidiennes de Bilibili (expérience, manga, avantages VIP) doivent être répétées à la main.
Sur plusieurs comptes, c'est fastidieux.

## Ce que ça fait vraiment
Exécute des tâches planifiées via les API de la plateforme : connexion par QR code, visionnage, pièces, loteries de lives, avantages VIP.
Un panneau web gère comptes, configuration, planning et journaux ; un hôte console sert aux ordonnanceurs externes.
Notifications optionnelles (Telegram, DingTalk, Teams, etc.).

## Comment c'est branché
```mermaid
flowchart TD
  WEB["Web Program.cs"] --> SCH["SchedulerService.cs"]
  CON["Console Program.cs"] --> APP["Application"]
  SCH --> JOB["Web/Jobs"]
  JOB --> APP
  APP --> DOM["DomainService"]
  DOM --> API["BiliBiliAgent"]
  WEB --> DB["BiliDbContext.cs"]
```

## Essayer
Aucune commande documentée dans le README ; il renvoie aux guides Docker, Podman, Helm ou exécutable, puis à la tâche `Login`.

## Coût et pièges
Les cookies Bilibili sont des secrets à protéger.
Respect des conditions de Bilibili à la charge de l'utilisateur ; automatiser expose potentiellement le compte.

## Ce que ce n'est pas
Pas un outil officiel ; le projet se dit destiné à l'apprentissage et au test.
La recette GitHub Actions est archivée et ne s'active pas telle quelle.

## Alternatives
- JunzhouLiu/BILIBILI-HELPER : projet de référence cité, à comparer pour le même usage.

## Pour toi
À ignorer : sans compte Bilibili il ne sert à rien, et l'intérêt technique se limite à un exemple .NET de planification.

