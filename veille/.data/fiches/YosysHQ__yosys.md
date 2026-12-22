---
schema: 1
depot: YosysHQ/yosys
source_readme_sha: 7e4161dd2e13500a
ecrite_le: 2026-12-22
nature: outil
deploiement: binaire
prerequis: [aucun]
cout: freemium
maturite: éprouvé
gouvernance: entreprise
alertes: []
verdict: ignorer
---

# YosysHQ/yosys

> **Synthèse logique RTL** libre pour concepteurs de circuits FPGA et ASIC en Verilog.

## Le problème
La synthèse de circuits dépend d'outils propriétaires peu scriptables.

## Ce que ça fait vraiment
Lit du Verilog et un sous-ensemble de SystemVerilog, convertit en représentation RTLIL, applique des passes d'optimisation et de mapping, puis écrit Verilog, SMT2 ou CXXRTL.

## Comment c'est branché
```mermaid
flowchart TD
  F["frontends"] --> K["kernel RTLIL"]
  K --> P["passes"]
  P --> L["libs"]
  P --> T["techlibs"]
  T --> B["backends"]
  Y["pyosys"] --> K
```

## Essayer
```bash
git clone --recurse-submodules https://github.com/YosysHQ/yosys.git
cd yosys
cmake --preset default
cmake --build build --parallel $(nproc)
./build/yosys
```

## Coût et pièges
Gratuit sous ISC ; l'analyse SystemVerilog et VHDL industrielle passe par la Tabby CAD Suite sous licence. La compilation demande de nombreuses dépendances ; OSS CAD Suite évite cela.

## Ce que ce n'est pas
Pas un outil de placement-routage ni un vérificateur de syntaxe : le README conseille Verilator pour le lint.

## Alternatives
- YosysHQ/sby : interface de vérification formelle complémentaire.

## Pour toi
Ignorer sauf projet d'accélérateur FPGA : c'est de la conception matérielle.

