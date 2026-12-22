---
schema: 1
depot: yetone/magpie-releases
source_readme_sha: daeb41fc8022d110
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: expérimental
gouvernance: une personne
alertes: [licence non déclarée, matière insuffisante, mainteneur unique]
verdict: ignorer
---

# yetone/magpie-releases

> **Dépôt de distribution** des binaires de magpie, dont le README ne décrit pas la fonction.

## Le problème
Non documenté pour magpie lui-même ; le dépôt sert à publier ses versions.

## Ce que ça fait vraiment
Un tag `v*` construit, signe et publie les binaires macOS, Windows et Linux.
Des scripts mettent à jour les formules Homebrew, Scoop, Nix et les manifestes winget.

## Comment c'est branché
```mermaid
flowchart TD
  a["latest.sh"] --> d["update-tap.sh"]
  d --> e["Formula/magpie.rb"]
  d --> g["bucket/magpie.json"]
  d --> j["nix/sources.json"]
  j --> i["flake.nix"]
  d --> k["winget"]
```

## Essayer
```bash
curl -fsSL https://usemagpie.ai/install.sh | sh
brew install magpie
```

## Coût et pièges
Modèle de prix non documenté. Linux exige GTK 3 et WebKitGTK 4.1 ; l'installation par `curl | sh` se relit avant.

## Ce que ce n'est pas
Pas le code source de magpie.
Sans licence déclarée.

## Alternatives
- Aucune citée dans le README.

## Pour toi
Ignorer : rien ici ne permet de juger ce que fait l'application ; aller voir le site avant d'installer.

