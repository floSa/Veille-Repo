---
schema: 1
depot: rushiranpise/Shizuku-Next
source_readme_sha: 3d3c4577919f7ab5
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: []
verdict: ignorer
---

# rushiranpise/Shizuku-Next

> Fork de Shizuku qui donne aux applications Android l'accès aux API système via ADB ou root.

## Le problème
Beaucoup de réglages Android exigent des droits que les applications ordinaires n'ont pas. Sans relais privilégié, il faut rooter ou taper des commandes ADB à la main.

## Ce que ça fait vraiment
Le gestionnaire appaire le débogage sans fil et démarre un serveur privilégié, qui sert les applications autorisées. Il ajoute redémarrage automatique, pare-feu par application, shell, journaux et explorateur de fichiers. Des modules ADB, expérimentaux, sont pris en charge. Le nom de paquet de Shizuku est conservé pour la compatibilité.

## Comment c'est branché
```mermaid
flowchart TD
  b["AdbPairingClient.kt"] --> a["AdbStarter.kt"]
  c["WatchdogService.kt"] --> a
  a --> i["starter.cpp"]
  i --> h["ServiceStarter.java"]
  h --> e["ShizukuService.java"]
  e --> f["ShizukuClientManager.java"]
  e --> k["FirewallApi.kt"]
```

## Essayer
```bash
git clone --recurse-submodules https://github.com/rushiranpise/Shizuku-Next.git
cd Shizuku-Next
./gradlew :manager:assembleDebug
```

## Coût et pièges
Android 7 minimum, 11 pour le débogage sans fil. La clé de signature diffère : il faut désinstaller Shizuku avant d'installer ce fork.

## Ce que ce n'est pas
Ce n'est pas un root : les droits dépendent du mode de démarrage. Certaines fonctions dépendent de l'appareil ou restent expérimentales. N'installer que des modules de confiance.

## Alternatives
- RikkaApps/Shizuku : l'application d'origine, si le fork n'apporte rien à votre usage.

## Pour toi
À ignorer : c'est un outil d'administration de téléphone Android, sans lien avec la donnée ou le MLOps.

