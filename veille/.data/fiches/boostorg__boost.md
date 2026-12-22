---
schema: 1
depot: boostorg/boost
source_readme_sha: 18c1931c1fde3c8c
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: []
verdict: ignorer
---

# boostorg/boost

> **Superprojet des bibliothèques C++ Boost, portables et relues par les pairs, pour développeurs C++.**

## Le problème
La bibliothèque standard C++ ne couvre pas tout : réseau asynchrone, système de fichiers avancé, métaprogrammation. Réécrire ces briques est risqué.

## Ce que ça fait vraiment
Regroupe de nombreuses bibliothèques indépendantes sous `libs/` (asio, filesystem, json, thread, python, program_options), souvent en en-têtes seuls. Une infrastructure commune compile avec B2 ou CMake, génère la documentation et suit les régressions sur Windows, Linux et macOS. Les sous-modules git relient les parties.

## Comment c'est branché
```mermaid
flowchart TD
  boot["bootstrap.sh"] --> build["Jamroot"]
  cmake["CMakeLists.txt"] --> libs["libs/"]
  build --> libs
  tools["tools/"] --> status["status/"]
  status --> libs
  ci["ci.yml"] --> build
  ci --> doc["doc/"]
```

## Essayer
Aucune commande documentée dans le README : il renvoie vers www.boost.org pour télécharger la version courante.

## Coût et pièges
Gratuit, licence BSL-1.0 compatible avec un usage commercial, sans attribution exigée pour les binaires. Compiler l'ensemble prend du temps et le clonage passe par des sous-modules. Besoin d'un compilateur C++.

## Ce que ce n'est pas
Pas un framework applicatif : une collection de bibliothèques que l'on pioche une par une.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer en veille : Boost est connu et stable, tu le prendras le jour où une extension C++ l'exige.

