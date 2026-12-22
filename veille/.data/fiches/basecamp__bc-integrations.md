---
schema: 1
depot: basecamp/bc-integrations
source_readme_sha: 629b0602dcff11de
ecrite_le: 2026-12-22
nature: liste
deploiement: rien à installer
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: [licence non déclarée]
verdict: ignorer
---

# basecamp/bc-integrations

> **Annuaire** des intégrations tierces de Basecamp, alimenté par les éditeurs via pull request.

## Le problème
Un éditeur qui s'intègre à l'API Basecamp veut être visible des utilisateurs.
Il faut un circuit simple et contrôlé pour s'inscrire.

## Ce que ça fait vraiment
On ajoute une icône PNG 256x256 et une entrée dans `integrations.yml`.
Chaque entrée porte titre, description de 160 caractères, URL https, image et catégorie.
Un contrôle s'exécute sur la pull request et liste ce qui est à corriger.
La liste validée alimente basecamp.com/extras.

## Comment c'est branché
```mermaid
flowchart TD
A["Pull request"] --> C["integrations.yml"]
A --> D["icons/"]
A --> E["bin/ci"]
E --> F["vérification des champs"]
C --> F
C --> H["basecamp.com/extras"]
```

## Essayer
Aucune commande documentée : on ouvre une pull request.

## Coût et pièges
L'URL doit pointer vers le site ou l'aide de votre produit, jamais vers un dépôt de code.
Aucune licence déclarée.

## Ce que ce n'est pas
Pas une bibliothèque d'intégration ni la documentation de l'API.
Pas de dépôt open source accepté comme cible.

## Alternatives
Aucune nommée dans le README.

## Pour toi
Ignorer, sauf si tu publies un produit branché sur Basecamp, car il n'y a rien à exécuter.

