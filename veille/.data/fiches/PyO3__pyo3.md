---
schema: 1
depot: PyO3/pyo3
source_readme_sha: 63c5b3e66179fdc7
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [version de Python]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: []
verdict: adopter
---

# PyO3/pyo3

> **Liaisons Rust et Python** pour écrire des extensions natives ou embarquer Python.

## Le problème
Les boucles Python critiques sont lentes et écrire des extensions en C est risqué.

## Ce que ça fait vraiment
Des macros exposent fonctions et classes Rust comme modules Python.
Il permet aussi d'exécuter du Python depuis un binaire Rust.
Supporte CPython, PyPy et GraalPy ; des outils comme polars, orjson ou tokenizers l'utilisent.

## Comment c'est branché
```mermaid
flowchart TD
  MAC["pyo3-macros"] --> MB["pyo3-macros-backend"]
  MB --> SRC["src"]
  BC["pyo3-build-config"] --> FFI["pyo3-ffi"]
  FFI --> SRC
  SRC --> TY["src/types"]
  PT["pytests"] --> SRC
```

## Essayer
```bash
python -m venv .env
source .env/bin/activate
pip install maturin
maturin init --bindings pyo3
maturin develop
```

## Coût et pièges
Gratuit. Il faut Rust 1.85 ou plus. Pour embarquer Python, une bibliothèque partagée est requise (`python3-dev`).
Mesurer les performances avec `maturin develop --release`.

## Ce que ce n'est pas
Pas un compilateur qui accélère du Python existant.
Il faut écrire du Rust.

## Alternatives
- PyO3/setuptools-rust : greffon setuptools si l'on garde une chaîne de build classique.
- PyO3/rust-numpy : complément pour l'API NumPy, pas un substitut.

## Pour toi
Adopter : c'est la voie directe pour accélérer un point chaud d'un pipeline data ou ML tout en restant en Python.

