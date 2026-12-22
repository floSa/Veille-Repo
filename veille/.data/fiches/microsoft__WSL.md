---
schema: 1
depot: microsoft/WSL
source_readme_sha: 80fdade6c111ecd5
ecrite_le: 2026-12-22
nature: outil
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: [télémétrie]
verdict: adopter
---

# microsoft/WSL

> **Sous-système Linux** pour Windows, qui exécute outils et applications Linux sans double amorçage.

## Le problème
Développer pour Linux depuis Windows imposait une machine virtuelle lourde ou un second système.

## Ce que ça fait vraiment
Exécute des outils et applications Linux non modifiés directement sous Windows.
Le noyau WSL2 et la prise en charge graphique (WSLg) vivent dans des dépôts liés.

## Comment c'est branché
Le diagramme fourni ne couvre que l'outillage du dépôt (tickets, diagnostics, distributions), pas le moteur WSL.
```mermaid
flowchart TD
  U["utilisateur"] --> T["ISSUE_TEMPLATE"]
  T --> W["actions GitHub"]
  W --> D["collect-networking-logs.ps1"]
  W --> C["triage/config.yml"]
  W --> V["validate-modern.py"]
  J["DistributionInfo.json"] --> W
```

## Essayer
```powershell
wsl --install
```

## Coût et pièges
Gratuit, réservé à Windows. Des données de diagnostic sont envoyées à Microsoft ; la télémétrie peut être désactivée.

## Ce que ce n'est pas
Pas une machine virtuelle classique à administrer, ni un environnement de production Linux.

## Alternatives
Le README ne nomme aucun concurrent, seulement la machine virtuelle et le double amorçage.

## Pour toi
À adopter si ton poste est sous Windows : c'est la base la plus simple pour Python, Docker et les outils MLOps.

