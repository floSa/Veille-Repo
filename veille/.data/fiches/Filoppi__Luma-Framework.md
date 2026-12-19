---
schema: 1
depot: Filoppi/Luma-Framework
source_readme_sha: 0c713fba5b0fd19f
ecrite_le: 2026-12-19
nature: outil
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence à vérifier, mainteneur unique]
verdict: ignorer
---

# Filoppi/Luma-Framework

> Framework de mods graphiques pour jeux DirectX 11, pour moddeurs de jeux sous Windows.

## Le problème
Améliorer le rendu d'un jeu (sortie HDR, DLSS) demande de remplacer des passes et des shaders sans le code source du jeu.

## Ce que ça fait vraiment
S'appuie sur l'add-on ReShade pour ajouter ou remplacer des passes de rendu par hooks DirectX. `Source/Core` fournit la base, chaque jeu a son module dans `Source/Games` et ses shaders HLSL dans `Shaders`. Un analyseur graphique capture les draw et dispatch DX.

## Comment c'est branché
```mermaid
flowchart TD
  A["Source/External"] --> B["Source/Core"]
  B --> C["Source/Games"]
  C --> D["Shaders/Prey"]
  C --> E["Shaders/INSIDE"]
  F["Source/Graphics Analyzer"] --> B
  G["Scripts/package.ps1"] --> C
```

## Essayer
Aucune commande : ouvrir `Luma.sln` dans Visual Studio et compiler, après avoir défini `LUMA_<JEU>_BIN_PATH`.

## Coût et pièges
Windows 11, SDK 10.0.26100.0, Visual Studio 2026 (composant C++), VC++ redist, ReShade 6.6.0+. Prey demande en plus vcpkg. Le débogage échoue souvent sur les jeux protégés par DRM.

## Ce que ce n'est pas
Pas un mod prêt à jouer : c'est un cadre de développement. Il est distinct des mods Starfield et Kingdom Come Deliverance, qui ne reposent pas dessus. DirectX 11 seulement.

## Alternatives
RenoDX (cité par le README, dont il s'inspire ; Luma va plus loin dans le remplacement de techniques de rendu).

## Pour toi
À ignorer : moddage graphique de jeux, sans rapport avec ton profil, et la licence est à vérifier avant tout réemploi.

