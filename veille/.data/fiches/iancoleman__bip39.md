---
schema: 1
depot: iancoleman/bip39
source_readme_sha: e58271086abbd2a8
ecrite_le: 2026-12-22
nature: outil
deploiement: rien à installer
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: [dernier commit ancien]
verdict: ignorer
---

# iancoleman/bip39

> **Convertisseur de phrases BIP39** en adresses et clés, dans le navigateur, pour utilisateurs de cryptomonnaies.

## Le problème
Retrouver les adresses et clés issues d'une phrase mnémonique demande de maîtriser les chemins de dérivation.

## Ce que ça fait vraiment
Saisit ou génère une phrase, applique un chemin de dérivation et liste les adresses et clés.
Fonctionne entièrement dans le navigateur.
`compile.py` produit un fichier HTML autonome utilisable hors ligne.

## Comment c'est branché
```mermaid
flowchart TD
  HTML["src/index.html"] --> IDX["src/js/index.js"]
  IDX --> JSB["src/js/jsbip39.js"]
  IDX --> ENT["src/js/entropy.js"]
  IDX --> COMB["libs/combined/index.js"]
  COMB --> BTC["bitcoinjs-lib.js"]
  COMP["compile.py"] --> STAND["bip39-standalone.html"]
```

## Essayer
```bash
python compile.py
python -m http.server
jasmine spec/tests.js
```

## Coût et pièges
Gratuit. Une phrase réelle saisie sur la version en ligne expose les fonds : utiliser la version autonome hors ligne.
Dernier push en avril 2024, 228 issues ouvertes.

## Ce que ce n'est pas
Pas un portefeuille : il ne signe ni n'envoie de transactions.
Il affiche des clés privées en clair.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer : outil de cryptomonnaies sans rapport avec la data ou l'IA.

