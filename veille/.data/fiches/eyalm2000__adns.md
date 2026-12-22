---
schema: 1
depot: eyalm2000/adns
source_readme_sha: 1b7520e968e1b8f2
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [mainteneur unique]
verdict: surveiller
---

# eyalm2000/adns

> **Client DNS privé** pour Android avec tableau de bord NextDNS natif.

## Le problème
Changer de DNS privé demande de fouiller les réglages, et NextDNS se pilote surtout par le web.

## Ce que ça fait vraiment
Active ou désactive le DNS privé d'Android (DNS sur TLS) sans VPN, avec règles par Wi-Fi et tuile rapide. Gère les profils, journaux et statistiques NextDNS, et les relie au DNS de l'appareil.

## Comment c'est branché
```mermaid
flowchart TD
  SG["settings.gradle.kts"] --> AB["app/build.gradle.kts"]
  LV["gradle/libs.versions.toml"] --> AB
  AB --> AS["app/src"]
  AB --> PR["app/proguard-rules.pro"]
  AS --> FL["fastlane/metadata"]
```

## Essayer
```bash
./gradlew assembleDebug
```

## Coût et pièges
Gratuit. Le contrôle du DNS système demande une configuration unique via Shizuku ou ADB ; la partie NextDNS demande un compte. La variante normale interroge GitHub au lancement, la FOSS non.

## Ce que ce n'est pas
Ni un VPN, ni un bloqueur local, ni du DNS sur HTTPS. Sans lien avec NextDNS en tant qu'entreprise.

## Alternatives
- AdAway : filtrage local plus personnalisable.
- BlockAds : filtrage par VPN local.
- RethinkDNS : pour NextDNS en DoH.

## Pour toi
À surveiller comme utilitaire personnel de confidentialité si vous utilisez NextDNS ; aucun apport professionnel en data.

