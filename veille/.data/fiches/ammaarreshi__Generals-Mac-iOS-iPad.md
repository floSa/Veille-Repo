---
schema: 1
depot: ammaarreshi/Generals-Mac-iOS-iPad
source_readme_sha: 6aa8438a1a259ccc
ecrite_le: 2026-12-22
nature: app
deploiement: compilation
prerequis: [compte à créer]
cout: payant
maturite: expérimental
gouvernance: une personne
alertes: [licence à vérifier, mainteneur unique]
verdict: surveiller
---

# ammaarreshi/Generals-Mac-iOS-iPad

> **Portage natif** de Command & Conquer Generals Zero Hour sur macOS, iPhone et iPad.

## Le problème
Un moteur DirectX 8 de 2003 ne tourne ni sur Metal ni sur iOS sans émulation.

## Ce que ça fait vraiment
Le moteur compilé en ARM64 rend DirectX 8 via DXVK patché puis MoltenVK vers Metal.
Il ajoute des commandes tactiles de jeu de stratégie et des correctifs. Le journal de portage documente chaque bug, l'ingénierie ayant été menée par Claude Code sous direction humaine.

## Comment c'est branché
```mermaid
flowchart TD
  CLIB["Core/Libraries"] --> CORE["Core/GameEngine"]
  CORE --> ZH["GeneralsMD : Zero Hour"]
  DX["dxvk-ios.patch"] --> DEV["GameEngineDevice"]
  CORE --> DEV
  SCR["scripts"] --> IOS["ios/project.yml"]
  IOS --> ZH
```

## Essayer
```bash
git clone https://github.com/ammaarreshi/Generals-Mac-iOS-iPad.git GeneralsX
cd GeneralsX
./scripts/build/macos/build-macos-zh.sh
./scripts/build/macos/deploy-macos-zh.sh
```

## Coût et pièges
Les données du jeu ne sont pas fournies (achat Steam). Mac Apple Silicon, Xcode, Vulkan SDK et un compte développeur Apple pour l'iPad.

## Ce que ce n'est pas
Ce n'est pas un jeu gratuit ni stable : iOS peut tuer l'app pour la mémoire et un crash en arrière-plan subsiste.
Le dernier push date de juillet 2026, à deux jours de la création.

## Alternatives
- fbraz3/GeneralsX : base macOS et Linux dont ce fork dérive.
- TheSuperHackers/GeneralsGameCode : mainline communautaire du code.

## Pour toi
À surveiller pour la méthode : le journal montre comment un agent de code mène un portage C++ lourd avec un humain qui teste, ce qui est instructif en IA.

