---
schema: 1
depot: amnezia-vpn/amneziawg-android
source_readme_sha: 0da5ce7afd832165
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [service tiers]
cout: gratuit
maturite: utilisable
gouvernance: entreprise
alertes: [matière insuffisante]
verdict: ignorer
---

# amnezia-vpn/amneziawg-android

> Application Android qui pilote des tunnels VPN AmneziaWG, pour les utilisateurs de ce protocole.

## Le problème
Utiliser AmneziaWG sur Android demande un client dédié. La ligne de commande n'est pas praticable sur téléphone.

## Ce que ça fait vraiment
Fournit une interface graphique (module `ui`) au-dessus d'un moteur réseau (module `tunnel`).
Le code natif, récupéré par sous-modules git, est compilé via `tunnel/tools`.
Le README ne détaille aucune autre fonction.

## Comment c'est branché
```mermaid
flowchart TD
  SET["settings.gradle.kts"] --> UIB["ui/build.gradle.kts"]
  SET --> TB["tunnel/build.gradle.kts"]
  UIB --> UISRC["ui/src"]
  UISRC --> TSRC["tunnel/src"]
  TB --> TSRC
  SUB[".gitmodules"] --> TOOLS["tunnel/tools CMakeLists.txt"]
  TOOLS --> TSRC
```

## Essayer
```bash
git clone --recurse-submodules https://github.com/amnezia-vpn/amneziawg-android
cd amneziawg-android
./gradlew assembleRelease
```

## Coût et pièges
Disponible sur le Play Store ; il faut un serveur AmneziaWG de l'autre côté. Sur macOS, la compilation peut demander `flock(1)`.

## Ce que ce n'est pas
Ce n'est ni un fournisseur VPN ni le serveur. La documentation se limite à la compilation.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer : client VPN mobile sans rapport avec la data ou l'IA.

