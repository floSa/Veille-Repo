---
schema: 1
depot: dgl/cgiirc
source_readme_sha: dbc1468e0b4a5f61
ecrite_le: 2026-12-22
nature: app
deploiement: autre
prerequis: [service tiers]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: [licence non déclarée, dernier commit ancien]
verdict: ignorer
---

# dgl/cgiirc

> **Passerelle web en Perl** pour accéder à IRC depuis un navigateur.

## Le problème
Un pare-feu restrictif ou un site sans client dédié empêche d'utiliser IRC.

## Ce que ça fait vraiment
Des scripts CGI s'appuient sur des modules Perl pour parler au serveur IRC, et servent une interface choisie (avec ou sans JavaScript). La configuration passe par `cgiirc.config` et des fichiers de formats.

## Comment c'est branché
```mermaid
flowchart TD
  CFG["cgiirc.config"] --> CGI["irc.cgi"]
  CGI --> IRC["modules/IRC.pm"]
  IRC --> CMD["Command.pm"]
  IRC --> EVT["Event.pm"]
  CGI --> UI["interfaces/default.pm"]
  UI --> CSS["style-default.css"]
```

## Essayer
Aucune commande documentée : éditer `cgiirc.config`, copier les fichiers dans `cgi-bin`, vérifier les permissions et ouvrir `irc.cgi`.

## Coût et pièges
Un serveur Unix avec CGI et Perl 5.004+ est requis. Chaque utilisateur occupe un processus web et un processus Perl, donc beaucoup de mémoire.

## Ce que ce n'est pas
Ce n'est ni un serveur IRC ni un bouncer. Architecture CGI ancienne, aucune licence reconnue par GitHub.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer : technologie datée, coûteuse en mémoire et sans rapport avec un travail data ou IA.

