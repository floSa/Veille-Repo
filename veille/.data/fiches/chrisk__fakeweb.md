---
schema: 1
depot: chrisk/fakeweb
source_readme_sha: 8ded9fe89ad03450
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [dernier commit ancien, mainteneur unique]
verdict: ignorer
---

# chrisk/fakeweb

> Bibliothèque Ruby qui simule les réponses HTTP dans les tests, sans toucher au code.

## Le problème
Des tests qui appellent de vrais services sont lents, instables et dépendants du réseau.

## Ce que ça fait vraiment
Elle intercepte Net::HTTP au niveau global : on enregistre une URI et sa réponse, fixe, rejouée ou en rotation. Elle peut bloquer tout appel réel, avec liste d'autorisation, et garde la dernière requête pour les assertions.

## Comment c'est branché
```mermaid
flowchart TD
  A["lib/fakeweb.rb"] --> B["lib/fake_web.rb"]
  B --> REG["registry.rb"]
  B --> NET["ext/net_http.rb"]
  NET --> REG
  REG --> RESP["responder.rb"]
  NET --> SOCK["stub_socket.rb"]
```

## Essayer
```bash
gem install fakeweb
```

## Coût et pièges
Gratuit, MIT. Il faut Ruby. Les corps de requête POST et PUT sont ignorés. Dernier push en 2019.

## Ce que ce n'est pas
Ce n'est pas un serveur factice : seul Net::HTTP et ses surcouches sont interceptés. Les clients basés sur une autre pile passent au travers.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer : Ruby, ancien, et une bibliothèque de test plus suivie s'impose pour un projet neuf.

