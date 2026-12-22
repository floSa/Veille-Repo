---
schema: 1
depot: osqzss/gps-sdr-sim
source_readme_sha: d880e87bb1e8f221
ecrite_le: 2026-12-22
nature: outil
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [archivé, dernier commit ancien]
verdict: ignorer
---

# osqzss/gps-sdr-sim

> Générateur de signal GPS simulé pour tester des récepteurs avec une radio logicielle.

## Le problème
Tester un récepteur GPS sur des trajets précis est impossible sans signal contrôlé.

## Ce que ça fait vraiment
Calcule pseudodistances et Doppler à partir d'éphémérides et d'une position ou trajectoire.
Produit des échantillons I/Q dans un fichier, en 1, 8 ou 16 bits.
Des lecteurs rejouent le fichier sur bladeRF, HackRF, Pluto, LimeSDR ou USRP.

## Comment c'est branché
```mermaid
flowchart TD
  EPH["brdc0010.22n"] --> SIM["gpssim.c"]
  TRAJ["circle.csv"] --> SIM
  SIM --> BL["bladeplayer.c"]
  SIM --> PL["plutoplayer.c"]
  SIM --> UHD["gps-sdr-sim-uhd.py"]
```

## Essayer
```bash
gcc gpssim.c -lm -O3 -o gps-sdr-sim
gps-sdr-sim -e brdc3540.14n -l 30.286502,120.032669,100
```

## Coût et pièges
Matériel radio à acheter, et inscription gratuite pour les éphémérides.
Brancher par câble avec atténuateur : émettre un faux GPS dans l'air est illégal dans beaucoup de pays.

## Ce que ce n'est pas
Pas un récepteur GPS ni un outil de positionnement.
Le mode dynamique est limité à 300 secondes par défaut.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer : banc d'essai radio spécialisé, archivé et à manier avec prudence légale.

