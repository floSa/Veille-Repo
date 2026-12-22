---
schema: 1
depot: Zimbra/zm-build
source_readme_sha: c997654ab68f299a
ecrite_le: 2026-12-22
nature: outil
deploiement: compilation
prerequis: [Docker]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: [licence non déclarée]
verdict: ignorer
---

# Zimbra/zm-build

> **Scripts de construction** de la version libre de Zimbra Collaboration Suite, pour administrateurs.

## Le problème
Assembler une suite de messagerie répartie sur de nombreux dépôts en un installateur unique.

## Ce que ça fait vraiment
`build.pl` lit les listes de dépôts dans `instructions/`, récupère les composants et lance l'empaquetage.
Les fichiers spec de `rpmconf` produisent les paquets rpm et deb.
`install.sh` et `zmsetup.pl` installent et configurent ensuite la suite.
Des images de développement Docker sont fournies.

## Comment c'est branché
```mermaid
flowchart TD
  A["build.pl"] --> B["config.build.in"]
  A --> C["FOSS_repo_list.pl"]
  C --> D["FOSS_staging_list.pl"]
  D --> E["bundling-scripts"]
  E --> F["rpmconf/Spec"]
  F --> G["install.sh"]
  G --> H["zmsetup.pl"]
```

## Essayer
```bash
git clone https://github.com/Zimbra/zm-build.git
cd zm-build
./build.pl -h
docker run -it zimbra/zm-base-os:devcore-ubuntu-16.04 bash
```

## Coût et pièges
Java 8, Ant, Maven, Ruby et Perl requis, sur Ubuntu 16.04 ou CentOS anciens.
Des fichiers tiers viennent de files.zimbra.com ; aucune licence déclarée.

## Ce que ce n'est pas
Ce n'est pas un installateur prêt à l'emploi : il faut le construire.
Il ne couvre que la version FOSS.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer, car c'est de la construction de serveur de messagerie sur systèmes anciens, sans lien avec la data.

