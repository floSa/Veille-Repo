---
schema: 1
depot: Leonxlnx/cinetic
source_readme_sha: 35719b13e964ebb1
ecrite_le: 2026-12-19
nature: extension
deploiement: npm
prerequis: [version de Python]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [mainteneur unique]
verdict: ignorer
---

# Leonxlnx/cinetic

> Skill de motion design pour agents de code : scénario, animation, montage sur musique et contrôle d'export.

## Le problème
Un agent de code qui produit une vidéo de lancement ou d'explication n'a ni direction artistique, ni outils de rythme et de contrôle d'export.

## Ce que ça fait vraiment
Cinetic Studio (Python) fournit à l'agent des guides de direction, huit effets de composition, des outils de lettrage, de son et de rythme, et un contrôle d'export. Un kit Remotion (React) permet de coder les films et de les modifier. Le brief passe par `SKILL.md` ; l'agent livre le film et son code source.

## Comment c'est branché
```mermaid
flowchart TD
  mk[".claude-plugin/marketplace.json"] --> ssk["SKILL.md"]
  ssk --> scr["scripts/fx.py, motion.py, tempo.py"]
  ssk --> sref["references/directing.md et effects.md"]
  nw["scripts/new-film.mjs"] --> films["src/films/forge/Film.tsx"]
  films --> kt["src/kit/index.ts"]
  kt --> lib["src/kit/library/type/ et ui/"]
  evs["evals/studio.py"] --> ssk
```

## Essayer
```bash
npx skills add Leonxlnx/cinetic --skill cinetic-studio
python -m pip install numpy scipy skia-python uharfbuzz opencv-python-headless
python skills/cinetic-studio/scripts/fx_preview.py --sheet out/FX.png --movie out/FX.mp4
python skills/cinetic-studio/scripts/tempo.py out/FX.mp4 --out out/pace.json --tail 1
```

## Coût et pièges
Gratuit. Python 3.10+ et FFmpeg (libx264, ffprobe) requis ; le kit Remotion suppose aussi Node, non précisé dans le README fourni. Les films par défaut sont en 1920×1080 à 60 images par seconde.

## Ce que ce n'est pas
Pas un éditeur vidéo : l'agent écrit le code du film. La qualité des films montrés est celle de l'auteur, non vérifiée ici.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer pour un profil data, IA ou MLOps : motion design hors de ton périmètre, sauf pour des vidéos de démonstration.

