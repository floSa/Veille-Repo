---
schema: 1
depot: cirosantilli/china-dictatorship
source_readme_sha: 2ccc7d6e14e86780
ecrite_le: 2026-12-19
nature: doc
deploiement: rien à installer
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence copyleft, mainteneur unique]
verdict: ignorer
---

# cirosantilli/china-dictatorship

> Dépôt militant de documents, images et miroirs critiquant le gouvernement chinois, pour contourner la censure.

## Le problème
Selon l'auteur, les contenus critiques envers le pouvoir chinois sont censurés et difficiles à relayer de manière durable.

## Ce que ça fait vraiment
Un long document AsciiDoc (images hébergées dans un dépôt séparé) regroupe sujets politiques et culturels, sert de « bombe de censure » et se duplique sur de nombreux miroirs : sites, paquets npm et PyPI, CDN. Il documente aussi quels miroirs ont été bloqués. Aucun diagramme n'est fourni, l'architecture du code n'est pas décrite.

## Comment c'est branché
Schéma simplifié d'après la fiche, sans diagramme fourni.
```mermaid
flowchart TD
  A["README.adoc"] --> B["Rendu HTML cirosantilli.com"]
  A --> C["china-dictatorship-media images"]
  A --> D["Miroirs GitLab Netlify Render"]
  A --> E["Paquet npm"]
  A --> F["Script push-mirrors"]
```

## Essayer
```bash
git clone https://github.com/cirosantilli/china-dictatorship
cd china-dictatorship
git checkout gh-pages
xdg-open README.html
```

## Coût et pièges
Gratuit. Le README avertit que les internautes en Chine continentale risquent des ennuis en marquant le dépôt d'une étoile. Le README fourni est tronqué, la suite n'a pas été lue.

## Ce que ce n'est pas
Pas un logiciel ni un jeu de données exploitable : c'est un contenu éditorial militant au ton polémique. Le paquet PyPI a été supprimé en 2023.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer : contenu politique hors sujet pour une veille data / IA / MLOps, sans outil réutilisable.

