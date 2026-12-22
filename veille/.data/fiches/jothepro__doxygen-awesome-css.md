---
schema: 1
depot: jothepro/doxygen-awesome-css
source_readme_sha: e80196e6be614aaa
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: rien à installer
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: [mainteneur unique]
verdict: ignorer
---

# jothepro/doxygen-awesome-css

> **Thème CSS** qui modernise la documentation HTML générée par Doxygen.

## Le problème
Le rendu HTML par défaut de Doxygen paraît daté, surtout sur mobile et sans mode sombre.

## Ce que ça fait vraiment
Il remplace l'habillage sans modifier la structure HTML de Doxygen, avec des variables CSS à ajuster.
Deux mises en page : barre de titre classique ou barre latérale seule.
Des extensions JavaScript optionnelles ajoutent bascule sombre, bouton de copie, table des matières et onglets. Utilisé par OpenCV, Zephyr ou wxWidgets.

## Comment c'est branché
```mermaid
flowchart TD
  dox["Doxyfile"] --> css["doxygen-awesome.css"]
  css --> side["doxygen-awesome-sidebar-only.css"]
  dox --> head["doxygen-custom/header.html"]
  head --> dark["darkmode-toggle.js"]
  head --> copy["fragment-copy-button.js"]
  head --> toc["interactive-toc.js"]
```

## Essayer
```bash
git submodule add https://github.com/jothepro/doxygen-awesome-css.git
cd doxygen-awesome-css
git checkout v2.5.0
```

## Coût et pièges
Gratuit, sous licence MIT. `HTML_COLORSTYLE` doit valoir `LIGHT` à partir de Doxygen 1.9.5.
Incompatible avec `FULL_SIDEBAR = YES` ; fonctionne au mieux de 1.9.1 à 1.9.4 et de 1.9.6 à 1.18.0.

## Ce que ce n'est pas
Ce n'est pas un générateur de documentation : Doxygen reste nécessaire.
Il n'apporte rien à une documentation produite avec un autre outil.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
Utile seulement si tu documentes du C++ avec Doxygen ; en Python ou data, il n'a pas d'usage.

