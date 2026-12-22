---
schema: 1
depot: gunnarmorling/1brc
source_readme_sha: 6151a8b79dfc1809
ecrite_le: 2026-12-22
nature: doc
deploiement: compilation
prerequis: [beaucoup de RAM]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: [dernier commit ancien]
verdict: surveiller
---

# gunnarmorling/1brc

> **Défi Java clos : agréger un milliard de lignes le plus vite possible.**

## Le problème
Difficile de savoir jusqu'où on peut optimiser une agrégation sur un gros fichier texte sans comparaisons réelles.

## Ce que ça fait vraiment
Génère un fichier de mesures météo puis compare des programmes calculant min, moyenne et max par station. Chaque participant fournit une classe et un script ; les résultats et les techniques (SIMD, GC, binaires natifs) sont publiés.

## Comment c'est branché
```mermaid
flowchart TD
  gen["create_measurements.sh"] --> java["CreateMeasurements.java"]
  eval["evaluate.sh"] --> run["calculate_average_*.sh"]
  run --> sub["CalculateAverage_*.java"]
  test["test.sh"] --> run
  test --> samples["samples"]
```

## Essayer
```bash
./mvnw clean verify
./create_measurements.sh 1000000000
```

## Coût et pièges
Java 21 et environ 12 Go de disque. Les temps viennent d'un serveur à 128 Go de RAM : ils ne se transposent pas tels quels. Concours fermé depuis janvier 2024.

## Ce que ce n'est pas
Pas une bibliothèque, et pas un banc d'essai rigoureux : variations de 3 % annoncées.

## Alternatives
Aucune alternative nommée dans le README ; la section Show & Tell recense d'autres langages et bases.

## Pour toi
Bon terrain d'apprentissage pour comparer des moteurs d'agrégation sur un même jeu, à lire pour les idées plus que pour le code.

