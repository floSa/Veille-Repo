---
schema: 1
depot: WordPress/php-ai-client
source_readme_sha: 8f3f7608dfbd9b7b
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [clé d'API]
cout: clé d'API à ta charge
maturite: utilisable
gouvernance: communauté
alertes: [licence copyleft, dépend d'un SaaS]
verdict: ignorer
---

# WordPress/php-ai-client

> **SDK PHP à API uniforme pour interroger plusieurs fournisseurs d'IA générative.**

## Le problème
Chaque fournisseur de modèles a sa propre API, et l'écosystème PHP manque d'une couche commune.

## Ce que ça fait vraiment
Génère texte, images et embeddings par une interface fluide, avec choix explicite ou automatique du modèle. Les embeddings exigent de nommer le modèle. Des événements PSR-14 permettent de journaliser. Utilisable hors WordPress.

## Comment c'est branché
```mermaid
flowchart TD
  AIC["src/AiClient.php"] --> BLD["src/Builders"]
  BLD --> MSG["src/Messages"]
  BLD --> RES["ModelResolver.php"]
  RES --> REG["ProviderRegistry.php"]
  REG --> ABS["AbstractProvider.php"]
  ABS --> RSL["src/Results"]
```

## Essayer
```bash
composer require wordpress/php-ai-client
```

## Coût et pièges
Projet PHP et clés d'API des fournisseurs, facturées à l'usage. La documentation est annoncée comme incomplète.

## Ce que ce n'est pas
Ce n'est pas un plugin WordPress ni un framework d'agents. Il n'héberge aucun modèle.

## Alternatives
Aucune nommée dans le README.

## Pour toi
Ignorer, sauf backend PHP, car en Python tu as déjà les SDK des fournisseurs ; la règle sur les embeddings reste une bonne idée.

