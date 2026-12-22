---
schema: 1
depot: gurecn/YuyanIme
source_readme_sha: 3601be8bd560bbdb
ecrite_le: 2026-12-22
nature: app
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [mainteneur unique]
verdict: ignorer
---

# gurecn/YuyanIme

> **Clavier de saisie chinoise hors ligne pour Android**, fondé sur le moteur Rime.

## Le problème
Les claviers chinois courants réclament trop de permissions, et Rime reste difficile à configurer.

## Ce que ça fait vraiment
Pinyin complet et double, écriture manuscrite, traits, anglais, avec lexiques extensibles.
Clavier à une main ou flottant, presse-papiers, thèmes.
Le README affirme ne demander ni réseau ni stockage et ne rien téléverser.

## Comment c'est branché
```mermaid
flowchart TD
  ST["settings.gradle"] --> BG["app/build.gradle"]
  LV["libs.versions.toml"] --> BG
  GM[".gitmodules"] --> BG
  BG --> MF["AndroidManifest.xml"]
  MF --> BA["BaseApplication.kt"]
  MF --> MX["res/xml/method.xml"]
```

## Essayer
```sh
git clone git@github.com:gurecn/YuyanIme.git
git submodule update --init --recursive
```

## Coût et pièges
Gratuit, installable depuis les releases ou des boutiques chinoises. Compiler exige Android Studio, JDK 17 et une clé de signature. Bogues connus sur Xiaomi, Samsung et au changement d'orientation.

## Ce que ce n'est pas
Pas un clavier pour le français. La saisie vocale est seulement prévue dans la conception, pas listée parmi les fonctions réalisées.

## Alternatives
Aucune nommée comme alternative ; le README cite les claviers Tongwen et Fcitx5 pour Android comme sources d'inspiration aux limites connues.

## Pour toi
À ignorer sauf si tu tapes en chinois : aucune brique réutilisable pour la data ou l'IA.

