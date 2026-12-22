---
schema: 1
depot: bitcoin/bitcoin
source_readme_sha: 45916e6961540c53
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: []
verdict: ignorer
---

# bitcoin/bitcoin

> **Nœud complet Bitcoin** de référence, qui valide blocs et transactions, avec portefeuille optionnel.

## Le problème
Sans nœud complet, on doit faire confiance à un tiers pour savoir ce qui est valide sur le réseau.

## Ce que ça fait vraiment
Il se connecte au réseau pair à pair, télécharge et valide intégralement la chaîne.
Il inclut un portefeuille et une interface graphique compilables en option, un service RPC et un client en ligne de commande.
La branche master n'est pas garantie stable ; les versions sont étiquetées.

## Comment c'est branché
```mermaid
flowchart TD
  user(("Bitcoin user")) --> daemon["bitcoind.cpp"]
  daemon --> net["net_processing.cpp"]
  net --> valid["tx_verify.cpp"]
  valid --> chain[("chainstate.cpp")]
  chain --> blocks[("blockstorage.cpp")]
  user --> wallet["wallet"]
  user --> cli["bitcoin-cli.cpp"]
```

## Essayer
```bash
ctest
build/test/functional/test_runner.py
```
Ces commandes lancent les tests après compilation ; les binaires se téléchargent sur bitcoincore.org.

## Coût et pièges
Gratuit. Un nœud complet télécharge toute la chaîne, donc du disque et de la bande passante. Une erreur sur un portefeuille peut coûter de l'argent.

## Ce que ce n'est pas
Pas un logiciel de minage clé en main ni un service d'échange. Les traductions ne passent pas par des pull requests.

## Alternatives
- bitcoin-core/gui : dépôt réservé au développement de l'interface graphique, même base de code.

## Pour toi
Sans lien avec la data ou l'IA : intéressant comme exemple de processus de revue exigeant, rien à intégrer.

