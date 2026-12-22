---
schema: 1
depot: idootop/open-xiaoai
source_readme_sha: 64cfb5a0dbeb91fe
ecrite_le: 2026-12-22
nature: outil
deploiement: compilation
prerequis: [service tiers]
cout: clé d'API à ta charge
maturite: expérimental
gouvernance: une personne
alertes: [archivé, mainteneur unique]
verdict: ignorer
---

# idootop/open-xiaoai

> **Reflashage d'enceintes Xiaomi** pour les brancher à un modèle de langage, pour bricoleurs.

## Le problème
Les enceintes connectées enferment la voix dans des commandes figées.
On ne peut pas choisir le modèle qui répond.

## Ce que ça fait vraiment
On patche le firmware pour ouvrir SSH, puis on installe un client Rust.
Le client envoie audio, mot de réveil et appels RPC à des serveurs d'exemples (xiaozhi, MiGPT, Gemini, stéréo).
Ne concerne que les modèles LX06 et OH2P.

## Comment c'est branché
```mermaid
flowchart TD
  P["client-patch"] --> F["flash-tool"]
  F --> C["client.rs"]
  C --> A["record.rs"]
  C --> K["kws.rs"]
  C --> R["rpc.rs"]
  R --> X["examples/xiaozhi"]
  R --> G["examples/gemini"]
```

## Essayer
Aucune commande documentée dans ce README : suivre les tutoriels liés (flash, client, puis une démo).

## Coût et pièges
Reflasher peut rendre l'enceinte inutilisable, et le projet n'est plus maintenu.
Les démos appellent des services de modèles dont la facture te revient.

## Ce que ce n'est pas
Ce n'est pas un produit officiel Xiaomi, et les autres modèles ne sont pas pris en charge.
Le README limite l'usage à la recherche et aux tests personnels.

## Alternatives
- idootop/migpt-next : sans reflashage.
- yihong0618/xiaogpt : sans flasher le matériel.
- hanxi/xiaomusic : pour d'autres enceintes.

## Pour toi
À ignorer : projet arrêté, lié à deux modèles précis, avec risque matériel.

