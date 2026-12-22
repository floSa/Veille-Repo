---
schema: 1
depot: paritytech/polkadot-sdk
source_readme_sha: f8fc78402b04f92d
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: [licence non déclarée]
verdict: ignorer
---

# paritytech/polkadot-sdk

> **Kit Rust** pour construire des blockchains et parachains connectées au réseau Polkadot, destiné aux développeurs.

## Le problème
Écrire une blockchain interopérable impose de refaire consensus, réseau, runtime et messagerie entre chaînes.
Les briques étaient auparavant réparties dans trois dépôts distincts.

## Ce que ça fait vraiment
Monorepo regroupant Substrate (primitives, pallets, client), Polkadot (nœud, runtime, XCM), Cumulus (parachains) et les ponts.
Les runtimes se compilent en WASM, avec une cible PolkaVM sur RISC-V.
Des gabarits dans `templates/` et un crate parapluie `umbrella/` facilitent la réutilisation.
Publication d'une version stable tous les trois mois, maintenue un an.

## Comment c'est branché
```mermaid
flowchart TD
  SP["substrate/primitives"] --> SF["substrate/frame : pallets"]
  SP --> SC["substrate/client"]
  SF --> PR["polkadot/runtime"]
  SC --> PN["polkadot/node"]
  PR --> XC["polkadot/xcm"]
  XC --> CP["cumulus/parachains"]
  TP["templates/"] --> SF
```

## Essayer
```bash
curl --proto '=https' --tlsv1.2 -sSf https://raw.githubusercontent.com/paritytech/polkadot-sdk/master/scripts/getting-started.sh | bash
```

## Coût et pièges
Chaîne d'outils Rust et dépendances système à installer, puis compilation d'un monorepo volumineux.
Le runtime réel de Polkadot n'est pas ici mais dans `fellowship/runtimes`.

## Ce que ce n'est pas
Ce n'est pas un portefeuille ni un nœud clé en main pour utilisateur final.
La licence n'est pas reconnue par le catalogue : la vérifier fichier par fichier avant réemploi.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer, car c'est de l'infrastructure blockchain en Rust sans lien avec un travail data, IA ou MLOps.

