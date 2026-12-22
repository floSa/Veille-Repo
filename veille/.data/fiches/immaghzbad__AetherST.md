---
schema: 1
depot: immaghzbad/AetherST
source_readme_sha: 9b884e24b2dba729
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: [licence à vérifier]
verdict: ignorer
---

# immaghzbad/AetherST

> **Client VPN et proxy** Android et Windows pour se connecter depuis des réseaux censurés.

## Le problème
Dans des réseaux filtrés, l'inspection des paquets bloque les VPN classiques.

## Ce que ça fait vraiment
Propose les transports MASQUE (HTTP/3 et HTTP/2), WireGuard, WireGuard imbriqué et Cloudflare Zero Trust.
Peut ajouter une seconde couche Psiphon ou Tor, avec recherche de passerelles et journaux en temps réel.

## Comment c'est branché
```mermaid
flowchart TD
  root["build.gradle.kts"] --> appsrc["app/src"]
  root --> csrc["composeApp/src"]
  libs["app/libs (psiphontunnel)"] --> appsrc
  msi["composeApp/patch-msi.ps1"] --> csrc
  appsrc --> upd["update.json et updatewin.json"]
  csrc --> upd
```

## Essayer
```bash
./gradlew :app:assembleRelease
./gradlew :composeApp:run
```

## Coût et pièges
Gratuit ; la compilation demande JDK 17 et le NDK Android. Le trafic transite par des réseaux tiers (Cloudflare, Psiphon, Tor) et l'usage peut être réglementé selon le pays.

## Ce que ce n'est pas
Pas une garantie d'anonymat ni d'audit de sécurité documenté.
Le mode tunnel via Tor n'accepte que MASQUE en HTTP/2.

## Alternatives
- psiphon-tunnel-core : le moteur Psiphon sous-jacent, si seule cette voie est utile.

## Pour toi
Ignorer : répond à un besoin de contournement réseau, sans rapport avec tes projets data, et la licence reste à vérifier.

