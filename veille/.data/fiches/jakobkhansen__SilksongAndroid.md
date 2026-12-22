---
schema: 1
depot: jakobkhansen/SilksongAndroid
source_readme_sha: 04ad3e2c9417b9f2
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: []
verdict: ignorer
---

# jakobkhansen/SilksongAndroid

> **Portage Android de Hollow Knight Silksong, compilé sur l'appareil, pour les possesseurs du jeu.**

## Le problème
Silksong n'est pas fourni pour Android.
Le porter demande d'ordinaire un PC, Unity et des manipulations.

## Ce que ça fait vraiment
L'APK récupère tes fichiers de jeu (Steam, GOG ou copie manuelle), télécharge la chaîne Unity et compile en IL2CPP arm64 avec Vulkan.
Gère le double écran, les sauvegardes cloud et des mods BepInEx 5 (bêta).
L'APK ne contient aucun contenu du jeu.

## Comment c'est branché
```mermaid
flowchart TD
  UI["SetupActivity.kt"] --> DL["SteamSession.kt et GogInstaller.kt"]
  DL --> CONV["Il2cppConverter.kt et NativeBuild.kt"]
  CONV --> SH["build-il2cpp.sh"]
  SH --> BS["tools/bundle-surgery"]
  BS --> GA["GameActivity.java"]
  MODS["Mods.kt"] --> MW["tools/mod-weaver"]
  MW --> PATCH["tools/silksong-patches"]
```

## Essayer
```bash
make player     # une fois : module lecteur Android d'Unity
make surgery    # une fois : construit bundle-surgery
make dev        # reconstruit et installe
```

## Coût et pièges
Il faut posséder le jeu, environ 8 Go libres et 20 à 30 minutes de compilation sur Snapdragon 8 Gen 2. Compiler l'APK depuis les sources demande le SDK Android, JDK 17 et .NET 8.

## Ce que ce n'est pas
Ce n'est pas un portage officiel ni une copie du jeu.
Le support des mods est en bêta et une bonne partie du code a été écrite avec l'aide d'une IA, relue et testée sur matériel réel selon l'auteur.

## Alternatives
Aucune citée dans le README.

## Pour toi
À ignorer pour ton profil : c'est un projet de jeu sur mobile, sans lien avec la data ou l'IA.

