---
schema: 1
depot: qist/tvbox
source_readme_sha: 5b8a119664bd5c3d
ecrite_le: 2026-12-22
nature: liste
deploiement: rien à installer
prerequis: [service tiers]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence non déclarée, mainteneur unique, dépend d'un SaaS]
verdict: ignorer
---

# qist/tvbox

> **Recueil de fichiers de configuration de sources vidéo pour lecteurs TVBox.**

## Le problème
Ces lecteurs sont vides sans fichiers décrivant les sources de vidéos et de direct.

## Ce que ça fait vraiment
Rassemble des JSON pointant vers des sources en JS ou Python et des archives jar, des listes de chaînes, et un script de génération locale.

## Comment c'est branché
```mermaid
flowchart TD
  J["jsm.json"] --> JS["js"]
  J --> PY["py"]
  F["fty.json"] --> XB["XBPQ"]
  X["xiaosa"] --> JAR["custom_spider.jar"]
  TL["tools/build_local.py"] --> JS
```

## Essayer
Aucune commande documentée.

## Coût et pièges
Gratuit, mais les contenus viennent de tiers sans garantie de légalité ; l'auteur demande de ne pas l'utiliser en Chine continentale. Des jar opaques sont exécutés.

## Ce que ce n'est pas
Pas un lecteur ni un service légal de vidéo. La validité des sources n'est pas garantie.

## Alternatives
- FongMi/Release : l'application conseillée pour lire ces configurations, pas un substitut au recueil.

## Pour toi
À éviter : risque juridique et code tiers non vérifiable, sans apport data.

