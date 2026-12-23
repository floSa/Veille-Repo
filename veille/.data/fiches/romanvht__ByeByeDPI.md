---
schema: 1
depot: romanvht/ByeByeDPI
source_readme_sha: 28514c038841d053
ecrite_le: 2026-12-23
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence copyleft]
verdict: ignorer
---

# romanvht/ByeByeDPI

> **Application Android** qui fait passer le trafic par ByeDPI, localement, contre le filtrage DPI.

## Le problème
Certains réseaux bloquent ou ralentissent des sites en inspectant les paquets (DPI).
Sans serveur distant ni VPN payant, un téléphone Android n'a pas de parade simple.

## Ce que ça fait vraiment
L'application lance ByeDPI sur le téléphone et y redirige le trafic, en mode VPN local ou proxy.
Le code C est appelé par JNI : byedpi pour la désynchronisation, hev-socks5-tunnel pour le tunnel.
Elle propose démarrage automatique, listes de paramètres en ligne de commande, tunnel par application, import et export des réglages.
Compatibilité améliorée avec Android TV et les boîtiers.

## Comment c'est branché
```mermaid
flowchart TD
  A["activities/MainActivity.kt"] --> B["services/ServiceManager.kt"]
  B --> C["services/ByeDpiVpnService.kt"]
  B --> D["services/ByeDpiProxyService.kt"]
  C --> E["core/TProxyService.kt"]
  D --> F["core/ByeDpiProxy.kt"]
  E --> G["cpp/hev-jni.c"]
  F --> H["cpp/byedpi-jni.c"]
```

## Essayer
```bash
git clone --recurse-submodules
./gradlew assembleRelease
```
La commande de clonage figure sans URL dans le README.

## Coût et pièges
Gratuit ; les réglages par défaut peuvent demander des ajustements pour être stables.
La compilation de hev_socks5_tunnel échoue sous Windows : passer par WSL. Vérifier que le téléchargement vient du site officiel byebyedpi.xyz.

## Ce que ce n'est pas
Pas un VPN : aucun serveur distant, aucun chiffrement, l'adresse IP reste visible.
La légalité du contournement de filtrage dépend du pays.

## Alternatives
- hufrea/byedpi : le moteur seul, sans interface Android.
- dovecoteescapee/ByeDPIAndroid : l'implémentation d'origine dont celle-ci est issue.

## Pour toi
À ignorer pour un profil data ou MLOps : utilitaire réseau pour téléphone, sans rapport avec les pipelines ou les modèles.

