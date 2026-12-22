---
schema: 1
depot: touchHLE/touchHLE
source_readme_sha: d9aad10f305e4744
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: expérimental
gouvernance: communauté
alertes: [licence copyleft]
verdict: ignorer
---

# touchHLE/touchHLE

> Émulateur haut niveau en Rust des premières applications iOS, surtout des jeux.

## Le problème
Les premiers jeux iOS ne tournent plus sur le matériel et les systèmes actuels.

## Ce que ça fait vraiment
Remplace iOS par ses propres implémentations de Foundation, UIKit, OpenGL ES et OpenAL.
Seul le code de l'application est émulé par le CPU.
Tourne sur bureau et Android ; la plupart des applications ne marchent pas encore.

## Comment c'est branché
```mermaid
flowchart TD
  bin["src/bin.rs"] --> dyld["dyld.rs"]
  dyld --> cpu["src/cpu"]
  cpu --> objc["objc/messages.rs"]
  objc --> fnd["frameworks/foundation"]
  fnd --> ui["frameworks/uikit"]
  cpu --> libc["src/libc"]
  ui --> win["window.rs"]
```

## Essayer
```bash
./touchHLE --help
```
Sous Windows, `.\touchHLE.exe "YourAppNameHere.ipa"`.

## Coût et pièges
Gratuit, MPL-2.0. Il faut un binaire d'application déchiffré et obtenu légalement.

## Ce que ce n'est pas
Pas un émulateur matériel d'iPhone.
Pas de support 64 bits, jamais, selon l'auteur.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer : rétro-jeu, sans usage professionnel.

