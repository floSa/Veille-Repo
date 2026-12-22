---
schema: 1
depot: j-shelfwood/voxy-neoforge
source_readme_sha: 68d4f92abb7d81ed
ecrite_le: 2026-12-22
nature: extension
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: expérimental
gouvernance: une personne
alertes: [licence à vérifier, mainteneur unique]
verdict: ignorer
---

# j-shelfwood/voxy-neoforge

> **Portage NeoForge non officiel** du mod Voxy, qui étend la distance de vue de Minecraft.

## Le problème
La version d'origine vise Fabric, et la couche de compatibilité ajoute un surcoût.

## Ce que ça fait vraiment
Rend le terrain lointain à détail réduit, avec transitions et brouillard.
Compile les modèles de blocs pour tous les types de rendu.
Des scripts valident la configuration Mixin et les signatures avant le JAR.
Iris, Nvidium et Vivecraft ne sont pas portés.

## Comment c'est branché
```mermaid
flowchart TD
  A["settings.gradle"] --> B["build.gradle"]
  C["gradle.properties"] --> B
  B --> D["src/main"]
  E["validate_mixin_config.py"] --> D
  F["test_signature_validation.sh"] --> D
```

## Essayer
```bash
git clone https://github.com/j-shelfwood/voxy-neoforge.git
cd voxy-neoforge
./gradlew build
```

## Coût et pièges
Java requis. Voxy est sous « All Rights Reserved », donc aucun JAR distribué : il faut compiler.
Sodium 0.6.13+ et Forgified Fabric API obligatoires.

## Ce que ce n'est pas
Ce n'est pas stable ni officiel : statut alpha.

## Alternatives
- MCRcortex/voxy : l'original Fabric.
- Sinytra/Connector : charger la version Fabric sans portage.

## Pour toi
À ignorer, car c'est un mod de jeu aux droits restrictifs.

