---
schema: 1
depot: fathyb/carbonyl
source_readme_sha: ffdbcc2bc83768e0
ecrite_le: 2026-12-22
nature: outil
deploiement: npm
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [dernier commit ancien, mainteneur unique]
verdict: surveiller
---

# fathyb/carbonyl

> **Navigateur Chromium** affiché dans un terminal, pour qui travaille en console ou via SSH.

## Le problème
Les navigateurs texte ne gèrent ni JavaScript ni vidéo. Sur une machine sans serveur graphique, consulter une page moderne est difficile.

## Ce que ça fait vraiment
Une bibliothèque Rust gère clavier, souris et rendu en séquences xterm, reliée à un Chromium et un Skia patchés. Il prend en charge la plupart des API web, dont WebGL, WebGPU, audio et vidéo.

## Comment c'est branché
```mermaid
flowchart TD
  CLI["src/cli/program.rs"] --> LIB["src/lib.rs"]
  IN["src/input/parser.rs"] --> BR["src/browser bridge"]
  LIB --> BR
  BR --> RS["render_service_impl.cc"]
  RS --> OUT["output/renderer.rs"]
  OUT --> XT["output/xterm.rs"]
  PS["scripts/patches.sh"] --> PT["patches/chromium"]
```

## Essayer
```bash
docker run --rm -ti fathyb/carbonyl https://youtube.com
npm install --global carbonyl
carbonyl https://github.com
```

## Coût et pièges
Gratuit. Sous Linux sans Docker, il faut les dépendances de Chromium. Compiler demande environ 100 Go de disque et une heure sur une grosse machine. Plus de commit depuis juillet 2024 : le Chromium embarqué vieillit.

## Ce que ce n'est pas
Pas de plein écran ni d'extensions. Ne pas l'utiliser pour naviguer sur des sites sensibles sans mises à jour de sécurité.

## Alternatives
- Lynx : meilleur rendu texte, sans JavaScript.
- Browsh : s'appuie sur Firefox, gère les extensions, plus gourmand.

## Pour toi
À surveiller pour voir une interface web sur un serveur en SSH, mais le dépôt figé interdit d'en dépendre.

