---
schema: 1
depot: aurickk/OpSec
source_readme_sha: 24c725517f25e74a
ecrite_le: 2026-12-22
nature: extension
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence copyleft, archivé]
verdict: ignorer
---

# aurickk/OpSec

> **Mod Fabric côté client** qui limite le pistage et l'identification des joueurs par les serveurs.

## Le problème
Un serveur peut deviner les mods installés ou sonder le réseau local via des packs de ressources et des clés de traduction.

## Ce que ça fait vraiment
Bloque les redirections de packs vers des adresses locales, isole le cache par compte, protège la résolution de clés, filtre canaux et packs connus, gère la signature du chat et coupe la télémétrie. Il peut aussi faire passer le client pour un client vanilla, et gère plusieurs comptes par jetons de session.

## Comment c'est branché
```mermaid
flowchart TD
  SET["settings.gradle.kts"] --> STONE["stonecutter.gradle"]
  BG["build.gradle"] --> STONE
  STONE --> VER["versions/*/gradle.properties"]
  VER --> CLI["src/client"]
  MAIN["src/main"] --> CLI
```

## Essayer
```bash
git clone https://github.com/aurickk/OpSec.git
cd OpSec
./gradlew build
```

## Coût et pièges
Java 17, 21 ou 25 selon la version, Fabric Loader et Fabric API. Des versions piégées circulent : ne télécharger que des sources officielles. Les jetons de session importés ou exportés en JSON sont sensibles.

## Ce que ce n'est pas
Ce n'est pas un outil pour contourner les règles ou bannissements, selon son auteur, même si le camouflage vanilla peut s'y prêter. Le dépôt est archivé et l'auteur dit l'avoir construit avec une IA.

## Alternatives
- ExploitPreventer : protection de base que certains préfèrent, compatible avec OpSec.

## Pour toi
À ignorer : dépôt archivé, propre à Minecraft ; seule la liste des techniques de pistage a un intérêt documentaire.

