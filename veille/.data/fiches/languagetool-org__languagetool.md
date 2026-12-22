---
schema: 1
depot: languagetool-org/languagetool
source_readme_sha: 999c7c74959a7bef
ecrite_le: 2026-12-22
nature: service
deploiement: autre
prerequis: [aucun]
cout: freemium
maturite: éprouvé
gouvernance: entreprise
alertes: [licence copyleft]
verdict: adopter
---

# languagetool-org/languagetool

> **Correcteur grammatical** multilingue à héberger soi-même ou à appeler par API HTTP.

## Le problème
Un correcteur orthographique simple laisse passer les fautes de grammaire et d'accord.
Envoyer ses textes à un service tiers pose un problème de confidentialité.

## Ce que ça fait vraiment
Le moteur `languagetool-core` analyse le texte avec les règles de chaque module de langue, pour plus de vingt langues dont le français.
Il s'utilise en serveur HTTP, application autonome, ligne de commande ou bibliothèque Java.
Un serveur public existe aussi, ainsi que des images Docker maintenues par la communauté.

## Comment c'est branché
```mermaid
flowchart TD
  POM["pom.xml racine Maven"] --> CORE["languagetool-core"]
  CORE --> LANG["languagetool-language-modules"]
  LANG --> SRV["languagetool-server"]
  LANG --> STA["languagetool-standalone"]
  LANG --> CMD["languagetool-commandline"]
  SRV --> HTTP["languagetool-http-client"]
```

## Essayer
```bash
git clone --depth 5 https://github.com/languagetool-org/languagetool.git
mvn clean test
./build.sh languagetool-standalone package -DskipTests
```

## Coût et pièges
Java 17 et Maven pour compiler ; plus de 1 500 Mo de disque pour un clone complet. Le cœur est gratuit (LGPL 2.1 ou plus).

## Ce que ce n'est pas
Les images Docker citées sont communautaires, pas officielles.
Ce dépôt est le cœur libre ; le README ne décrit pas les offres payantes.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À adopter en serveur local pour relire des textes ou nettoyer des corpus sans envoyer de données dehors.

