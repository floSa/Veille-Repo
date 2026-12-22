---
schema: 1
depot: pass-with-high-score/blockads-android
source_readme_sha: aa149c82c8cf33e1
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence copyleft, mainteneur unique, télémétrie]
verdict: surveiller
---

# pass-with-high-score/blockads-android

> **Bloqueur de publicités Android par filtrage DNS local, avec ou sans root.**

## Le problème
Publicités, traqueurs et domaines malveillants passent par toutes les applications du téléphone.
Un bloqueur de navigateur ne couvre pas le reste.

## Ce que ça fait vraiment
Les requêtes DNS passent par un VPN local ou iptables et sont filtrées par un tunnel Go.
Listes intégrées, règles personnalisées, DoH, journal des requêtes.
Filtrage HTTPS optionnel par interception limitée aux navigateurs choisis.

## Comment c'est branché
```mermaid
flowchart TD
  app["app/ : Compose"] --> tun["tunnel/ : blocker.go"]
  tv["blockadstv/"] --> tun
  tun --> int["tunnel/internal/"]
  rules["rules/"] --> app
  build["build_tunnel.sh"] --> aar["tunnel.aar"]
  aar --> app
```

## Essayer
```bash
git clone --filter=blob:limit=1m https://github.com/pass-with-high-score/blockads-android.git
cd blockads-android
./gradlew assembleDebug
```

## Coût et pièges
JDK 17 et SDK Android 36 pour compiler.
Le filtrage HTTPS demande d'installer un certificat racine ; rapports de plantage et télémétrie sont optionnels.

## Ce que ce n'est pas
Ce n'est pas un VPN d'anonymat : le tunnel reste local.
Les applications à certificat épinglé ne sont pas filtrées en HTTPS.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À surveiller pour ton téléphone ; n'active l'interception HTTPS qu'en connaissance de cause, car elle donne à l'application la vue sur le trafic du navigateur.

