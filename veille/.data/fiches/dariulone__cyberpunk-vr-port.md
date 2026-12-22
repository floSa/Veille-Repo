---
schema: 1
depot: dariulone/cyberpunk-vr-port
source_readme_sha: de3de78a9e19a340
ecrite_le: 2026-12-22
nature: extension
deploiement: autre
prerequis: [GPU]
cout: gratuit
maturite: expérimental
gouvernance: une personne
alertes: [mainteneur unique]
verdict: ignorer
---

# dariulone/cyberpunk-vr-port

> **Mod VR** pour Cyberpunk 2077 : stéréo réelle, suivi de tête et mains pilotées par manettes.

## Le problème
Cyberpunk 2077 n'a pas de mode VR : ni stéréo, ni visée aux mains, ni corps suivant le casque.

## Ce que ça fait vraiment
Un plugin RED4ext pilote OpenXR, rend une vraie seconde vue et propose l'AFW pour alléger le GPU.
Il ajoute corps complet en VR, rechargement physique sur treize armes, mêlée par gestes, conduite, frame generation et upscalers par œil.

## Comment c'est branché
```mermaid
flowchart TD
  MAIN["src/Main.cpp"] --> HOOKS["src/Hooks"]
  HOOKS --> REND["src/Render"]
  REND --> SHAD["src/Shaders"]
  MAIN --> LUA["src/Lua"]
  LUA --> CET["mods/cet"]
  SCR["scripts/"] --> MAIN
```

## Essayer
```bash
cmake --build build --config Release --target cyberpunkvrport_stereo
pwsh scripts\deploy_stereo.ps1 -GameRoot "<game root>"
```

## Coût et pièges
Gratuit, mais il faut le jeu en version 2.5, RED4ext 1.31.0 au moins, un casque VR et un bon GPU. Un autre proxy `dxgi.dll` entre en conflit.

## Ce que ce n'est pas
Pas un produit affilié à CD Projekt Red ; le README le dit expérimental et conseille de sauvegarder.
Les offsets du moteur sont liés à la version du jeu : une mise à jour peut le casser.

## Alternatives
- R.E.A.L. VR : autre solution citée, incompatible avec ce plugin en même temps.

## Pour toi
Ignorer : travail d'injection graphique intéressant à lire, mais sans usage pour un profil data ou IA.

