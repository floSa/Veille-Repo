---
schema: 1
depot: pppscn/SmsForwarder
source_readme_sha: eef53351125beeb6
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [mainteneur unique, télémétrie]
verdict: ignorer
---

# pppscn/SmsForwarder

> **Application Android** qui relaie SMS, appels et notifications vers des messageries, pour téléphones secondaires.

## Le problème
Les SMS et codes reçus sur un téléphone laissé de côté restent invisibles.
Il faut le consulter à la main.

## Ce que ça fait vraiment
Surveille SMS, appels entrants et notifications d'applications, puis les renvoie selon des règles.
Cibles : robots DingTalk, WeChat Work, Feishu, e-mail, Bark, webhook, Server酱, PushPlus, SMS.
Un mode serveur permet d'envoyer des SMS ou de consulter contacts et batterie à distance (V3.0).
Des tâches automatiques et raccourcis s'ajoutent depuis la v3.3.

## Comment c'est branché
```mermaid
flowchart TD
  ROOT["build.gradle"] --> BLD["app/build.gradle"]
  VER["versions.gradle"] --> BLD
  CHN["app/channel"] --> BLD
  BLD --> SRC["app/src"]
  LIB["app/libs/frpclib.aar"] --> SRC
```

## Essayer
Aucune commande documentée : on télécharge l'APK depuis les releases GitHub ou le miroir Gitee.

## Coût et pièges
Android 4.4 à 13.0 annoncé. L'application transmet des données très sensibles (codes reçus par SMS) à des services tiers.
Le README réserve l'usage au test et à l'étude, interdit l'usage commercial et signale un envoi de version vers Umeng.

## Ce que ce n'est pas
Pas une passerelle SMS d'entreprise, ni un outil garanti sur le plan légal : l'auteur décline toute responsabilité.
La mention d'usage non commercial contredit l'esprit de la licence BSD.

## Alternatives
- TranspondSms : le prototype dont le projet est issu.

## Pour toi
À ignorer : sans rapport avec data ou MLOps, et confier des SMS à un relais demande une confiance que rien ici n'établit.

