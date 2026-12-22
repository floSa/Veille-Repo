---
schema: 1
depot: GeeDook/mirava
source_readme_sha: f1889ac32e084b6e
ecrite_le: 2026-12-22
nature: liste
deploiement: rien à installer
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: []
verdict: ignorer
---

# GeeDook/mirava

> **Liste de miroirs** de paquets hébergés en Iran, avec script de vérification.

## Le problème
Lors de coupures ou de restrictions, les dépôts de paquets internationaux deviennent inaccessibles depuis l'Iran.

## Ce que ça fait vraiment
Recense des miroirs locaux (Linux, PyPI, npm, Docker, Hugging Face) et quelques miroirs mondiaux.
`check_mirrors.sh` teste en parallèle leur disponibilité.

## Comment c'est branché
```mermaid
flowchart TD
  MK["Makefile"] --> CK["check_mirrors.sh"]
  CK --> YL["mirrors_list.yaml"]
  YL --> RD["README.md"]
  RD --> FA["README.fa.md"]
  CT["CONTRIBUTING.md"] -.-> YL
```

## Essayer
```bash
curl -fsSL https://raw.githubusercontent.com/MiravaOrg/Mirava/refs/heads/main/check_mirrors.sh | bash
```

## Coût et pièges
Gratuit. Le script ignore les erreurs SSL (`--insecure`), et un miroir tiers peut servir des paquets modifiés.

## Ce que ce n'est pas
Pas une garantie de fiabilité ni d'intégrité des miroirs listés.

## Alternatives
- Les miroirs TUNA, USTC ou NJU cités dans le README, hors d'Iran.

## Pour toi
Ignorer : utile uniquement si tu travailles depuis l'Iran ou pour des utilisateurs là-bas.

