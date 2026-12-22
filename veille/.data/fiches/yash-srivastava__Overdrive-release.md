---
schema: 1
depot: yash-srivastava/Overdrive-release
source_readme_sha: 94f7e6a52bf07a60
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [mainteneur unique]
verdict: ignorer
---

# yash-srivastava/Overdrive-release

> **Caméra embarquée** et mode surveillance pour les véhicules BYD sous DiLink.

## Le problème
Les propriétaires de BYD veulent enregistrer et surveiller leur voiture sans abonnement ni stockage en ligne imposé.

## Ce que ça fait vraiment
L'application enregistre en roulant et à l'arrêt, détecte mouvements et chocs, sauvegarde vers des stockages choisis et offre un accès distant par tunnels. Elle publie la télémétrie vers Home Assistant par MQTT et peut piloter le véhicule si on l'active.

## Comment c'est branché
```mermaid
flowchart TD
  gradle["app/build.gradle.kts"] --> src["app/src"]
  stubs["stubs-bydauto"] --> src
  voice["tools/voice"] --> src
  wg["tools/wireguard"] --> src
  tail["build-libtailscale.sh"] --> src
```

## Essayer
```bash
adb shell am get-current-user
adb shell pm install-existing --user 13 com.overdrive.app
```

## Coût et pièges
ADB sans fil et redémarrage forcé requis. Le pilotage et la désactivation d'aides à la conduite touchent à la sécurité ; un contournement du blocage opérateur est aussi proposé.

## Ce que ce n'est pas
Ce n'est pas un logiciel du constructeur, et il ne concerne que les véhicules BYD compatibles.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer sauf si tu possèdes une BYD ; les commandes sur un véhicule réel demandent de la prudence.

