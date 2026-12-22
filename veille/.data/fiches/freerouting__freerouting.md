---
schema: 1
depot: freerouting/freerouting
source_readme_sha: b4290dc8a623fdff
ecrite_le: 2026-12-22
nature: outil
deploiement: binaire
prerequis: [aucun]
cout: freemium
maturite: éprouvé
gouvernance: une personne
alertes: [licence copyleft, mainteneur unique]
verdict: ignorer
---

# freerouting/freerouting

> **Autorouteur de circuits imprimés** pour concepteurs utilisant KiCad et autres logiciels au format DSN.

## Le problème
Router à la main les pistes d'un circuit imprimé prend des heures.

## Ce que ça fait vraiment
Lit un fichier `.dsn`, route les connexions et exporte une session `.ses`.
Fonctionne en interface graphique, ligne de commande, API ou serveur MCP.
Images Docker et intégrations KiCad, Fusion et EasyEDA.

## Comment c'est branché
```mermaid
flowchart TD
  G["build.gradle"] --> M["src/main"]
  TS["src/test"] --> M
  KI["integrations/KiCad"] --> M
  MC["integrations/mcp-server"] --> M
  BE["scripts/benchmark"] --> M
```

## Essayer
```bash
java -jar path/to/freerouting.jar -de MyBoard.dsn -do MyBoard.ses -inc GND,VCC
npx -y @freerouting/freerouting-mcp-server
```

## Coût et pièges
Java JRE 25 pour le jar. L'API publique est en bêta et demande une clé. Le mainteneur se limite à environ 4 heures par semaine.

## Ce que ce n'est pas
Pas un logiciel de CAO complet.
Le routage peut durer de quelques minutes à plusieurs heures.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer sauf projet matériel : l'électronique sort du champ data, malgré le serveur MCP.

