---
schema: 1
depot: lightphone/light-sdk
source_readme_sha: e4041ea240c13d78
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: compilation
prerequis: [compte à créer]
cout: gratuit
maturite: expérimental
gouvernance: entreprise
alertes: []
verdict: ignorer
---

# lightphone/light-sdk

> **SDK Android** pour créer des outils minimalistes destinés au Light Phone III.

## Le problème
Développer pour un téléphone volontairement limité demande un cadre qui restreint API et dépendances.

## Ce que ça fait vraiment
Fournit `:sdk:client`, une application d'exemple `:tool` et des composants d'interface Compose.
Un plugin Gradle valide dépendances et manifeste.
Les outils sont compilés par un builder Python depuis un commit public, puis signés.
Le module `trust` vérifie les paquets selon un format de bundle.

## Comment c'est branché
```mermaid
flowchart TD
  F["tool/HomeScreen.kt"] --> A["sdk/client LightActivity.kt"]
  A --> B["sdk/ui LightTheme.kt"]
  A --> D["sdk/shared LightServiceMethod.kt"]
  D --> C["sdk/server LightSdkService.kt"]
  C --> E["sdk/trust LightTrustBundleVerifier.kt"]
  I["builder/recipe.py"] --> J["signer/signing.py"]
  H["plugin/LightSdkPlugin.kt"] --> F
```

## Essayer
Aucune commande documentée : ouvrir le projet dans Android Studio et modifier `HomeScreen`.

## Coût et pièges
Émulateur ou Light Phone III ; certaines fonctions exigent le matériel ou l'émulateur LightOS.
Le dépôt est en chantier et le LightOS diffusé ne gère pas encore ces outils ; publication soumise à revue.

## Ce que ce n'est pas
Pas un SDK Android généraliste : API et bibliothèques sont restreintes.
Les outils communautaires doivent être open source.

## Alternatives
Aucune nommée dans le README.

## Pour toi
Ignorer : cible un matériel de niche encore instable, sans lien avec la data ou le MLOps.

