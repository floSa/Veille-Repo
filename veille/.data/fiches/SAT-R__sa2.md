---
schema: 1
depot: SAT-R/sa2
source_readme_sha: c1c124461b96ab5b
ecrite_le: 2026-12-22
nature: app
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: expérimental
gouvernance: communauté
alertes: [licence non déclarée]
verdict: ignorer
---

# SAT-R/sa2

> **Décompilation en cours** des jeux Sonic Advance, pour passionnés de rétro-ingénierie GBA.

## Le problème
Sans code source, modder ou porter ces jeux oblige à manipuler du binaire.
Le comportement du moteur reste opaque.

## Ce que ça fait vraiment
Le dépôt reconstruit des ROM à l'identique à partir de code C, données, graphismes et MIDI extraits.
Environ 60 fonctions de SA2 ne correspondent pas encore et plus de 600 restent sans nom.
Des ports SDL, PS2 et PSP sont possibles, avec affichage large.

## Comment c'est branché
```mermaid
flowchart TD
  MK["Makefile"] --> SRC["src/game"]
  SRC --> PLT["src/platform"]
  SRC --> ASM["asm/non_matching"]
  MK --> GBA["tools/gbagfx"]
  GBA --> GFX["graphics"]
  M2A["tools/mid2agb"] --> SND["sound/sa2"]
```

## Essayer
```bash
make sdl
make sdl_win32
make ps2
```

## Coût et pièges
Toolchain GBA à installer selon les instructions du dépôt ; PS2DEV ou PSPDEV pour ces cibles.
Pas de licence, et le jeu original appartient à ses éditeurs. Contributions issues de LLM refusées.

## Ce que ce n'est pas
Ce n'est pas un projet terminé, ni un jeu libre de droits.
Le portage Win32 OpenGL ne fonctionne pas.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer : loisir de rétro-ingénierie, juridiquement fragile et sans lien avec la data.

