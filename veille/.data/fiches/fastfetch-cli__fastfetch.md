---
schema: 1
depot: fastfetch-cli/fastfetch
source_readme_sha: ee92bfb206474970
ecrite_le: 2026-12-22
nature: outil
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: []
verdict: adopter
---

# fastfetch-cli/fastfetch

> **Outil en ligne de commande** affichant les informations système, pour utilisateurs de terminal multiplateforme.

## Le problème
Connaître d'un coup d'œil le matériel, le système et l'adresse réseau d'une machine demande plusieurs commandes.
neofetch, la référence précédente, n'est plus actif selon le README.

## Ce que ça fait vraiment
Écrit surtout en C, il détecte CPU, GPU, mémoire, OS, réseau et plus, avec une implémentation par système (Linux, macOS, Windows, BSD, Android, Haiku, SunOS).
La configuration est en JSONC, avec des préréglages fournis et un format par module.
La sortie JSON est disponible pour les scripts.

## Comment c'est branché
```mermaid
flowchart TD
  E["src/fastfetch.c"] --> C["jsonconfig.c"]
  C --> P["presets/"]
  E --> M["modules.c"]
  M --> D["src/modules (cpu, gpu, os)"]
  D --> Pl["src/detection par système"]
  M --> T["src/3rdparty (yyjson)"]
```

## Essayer
```bash
fastfetch
fastfetch -c all.jsonc
fastfetch --gen-config
```

## Coût et pièges
Gratuit. Certaines distributions fournissent des versions anciennes non supportées.
Le module `Command` exécute des commandes shell : relire tout fichier de configuration venant d'un tiers.

## Ce que ce n'est pas
Pas un outil de supervision : il donne un instantané, pas un suivi dans le temps.
La compatibilité hors x86-64 et aarch64 n'est pas garantie.

## Alternatives
- neofetch : l'outil historique, auquel fastfetch se compare, mais jugé moins maintenu et moins précis.

## Pour toi
À adopter : `--format json` permet d'inventorier rapidement GPU et mémoire de machines d'entraînement sans écrire de script dédié.

