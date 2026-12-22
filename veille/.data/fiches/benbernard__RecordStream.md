---
schema: 1
depot: benbernard/RecordStream
source_readme_sha: 8102054bfcf020d4
ecrite_le: 2026-12-22
nature: outil
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: [licence à vérifier, mainteneur unique]
verdict: surveiller
---

# benbernard/RecordStream

> **Commandes composables pour créer, transformer et afficher des flux d'enregistrements JSON.**

## Le problème
Filtrer et agréger des logs ou des CSV en ligne de commande oblige à empiler awk, sed et jq.

## Ce que ça fait vraiment
Plus de 40 commandes `recs` enchaînées par des pipes : lecture depuis CSV, base de données, processus ou XML, filtre, tri, jointure, agrégation, sortie en table ou CSV. Réécrit en TypeScript avec Bun ; l'ancienne version Perl est conservée.

## Comment c'est branché
```mermaid
flowchart TD
  BIN["bin/recs.ts"] --> DSP["src/cli/"]
  DSP --> OPS["src/operations/"]
  OPS --> AGG["src/aggregators/"]
  OPS --> SNP["src/snippets/"]
  OPS --> CLP["src/clumpers/"]
  TST["tests/"] --> OPS
```

## Essayer
```bash
curl -fsSL https://raw.githubusercontent.com/benbernard/RecordStream/master/install.sh | bash
recs fromcsv --header purchases.csv \
  | recs collate --key customer -a sum,amount \
  | recs totable
```

## Coût et pièges
Gratuit. L'installation passe par un script distant à relire ; le binaire vérifie les mises à jour chaque jour, désactivable avec `--no-update-check`.

## Ce que ce n'est pas
Ce n'est pas un moteur de données massives ni un orchestrateur. Les extraits de code exécutés ne doivent pas venir d'une source non fiable.

## Alternatives
Aucune nommée dans le README.

## Pour toi
Surveiller, car c'est pratique pour explorer des JSON Lines au terminal, mais DuckDB ou pandas couvrent déjà l'essentiel.

