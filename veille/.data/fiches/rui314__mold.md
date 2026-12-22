---
schema: 1
depot: rui314/mold
source_readme_sha: 2b8bca75b636be06
ecrite_le: 2026-12-22
nature: outil
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: []
verdict: surveiller
---

# rui314/mold

> **Éditeur de liens Unix** remplaçant les linkers existants pour accélérer les builds C, C++ et Rust.

## Le problème
Sur de gros binaires, l'édition des liens domine chaque cycle de modification, compilation et test.

## Ce que ça fait vraiment
Lie les fichiers objets en exploitant le parallélisme, pour ELF et Mach-O selon le code.
Prend en charge de nombreuses architectures, dont x86-64 et ARM.
S'active par `-fuse-ld=mold`, par la configuration Cargo, ou en préfixant la commande avec `mold -run`.
L'auteur mesure un gain par rapport à lld et wild sur ses propres benchmarks.

## Comment c'est branché
```mermaid
flowchart TD
  CLI["cli/main.rs"] --> ECMD["elf/cmdline.rs"]
  COM["common"] --> ECTX["elf/context.rs"]
  ECMD --> ECTX
  ECTX --> ECH["elf/chunks"]
  ECH --> EAR["elf/arch"]
  CLI --> MCH["macho/chunks"]
  TST["tests"] --> CLI
```

## Essayer
```bash
git clone https://github.com/rui314/mold.git
cd mold
cargo build --release
mold -run make
```

## Coût et pièges
Gratuit, MIT. Compiler demande Rust 1.95 ou plus, Git et un compilateur C ; des binaires Linux existent. `mold -run` ne marche que sous Linux et FreeBSD.

## Ce que ce n'est pas
Pas un compilateur : il n'accélère que la phase de liaison.
Peu de gain sur de petits programmes.

## Alternatives
- LLVM lld : déjà présent dans les chaînes LLVM.
- wild : autre linker rapide comparé dans le README.

## Pour toi
À surveiller, car il n'est utile que si tu compiles des extensions natives ou de gros projets en CI ; pour du Python pur, sans objet.

