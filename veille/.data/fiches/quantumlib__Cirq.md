---
schema: 1
depot: quantumlib/Cirq
source_readme_sha: d85539f08efcb8ab
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: pip
prerequis: [version de Python]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: []
verdict: surveiller
---

# quantumlib/Cirq

> **Bibliothèque Python** pour écrire, transformer et simuler des circuits quantiques, portée par Google.

## Le problème
Sur les machines quantiques bruitées, les détails du matériel comptent. Une abstraction trop haute les cache.

## Ce que ça fait vraiment
Définit des portes et des circuits paramétrés.
Compile et optimise les circuits, modélise le matériel et le bruit.
Simule en interne, ou avec qsim pour la performance.
Des paquets séparés ciblent Google, IonQ, Pasqal et AQT.

## Comment c'est branché
```mermaid
flowchart TD
  G["cirq-google"] --> CORE["cirq-core/cirq"]
  I["cirq-ionq"] --> CORE
  P["cirq-pasqal"] --> CORE
  A["cirq-aqt"] --> CORE
  W["cirq-web"] --> CORE
  EX["examples"] --> CORE
```

## Essayer
```bash
pip install cirq
```

## Coût et pièges
Python 3.11 ou plus. La simulation est gratuite mais coûte vite cher en mémoire quand le nombre de qubits monte. L'accès à un vrai processeur quantique passe par les fournisseurs, avec leurs conditions.

## Ce que ce n'est pas
Ce n'est pas un produit officiellement pris en charge par Google. Ce n'est pas un accès direct à du matériel.

## Alternatives
- quantumlib/qsim : pour les gros circuits à simuler.
- quantumlib/Stim : pour la correction d'erreurs et les circuits de Clifford.
- tensorflow/quantum : pour l'apprentissage automatique quantique.

## Pour toi
À surveiller par curiosité : le calcul quantique ne touche pas encore les pipelines data ou IA courants, sauf recherche en apprentissage quantique.

