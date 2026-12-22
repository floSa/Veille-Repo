---
schema: 1
depot: actions/upload-artifact
source_readme_sha: 82e3d7226dabea93
ecrite_le: 2026-12-22
nature: extension
deploiement: rien à installer
prerequis: [compte à créer]
cout: freemium
maturite: éprouvé
gouvernance: entreprise
alertes: [dépend d'un SaaS]
verdict: adopter
---

# actions/upload-artifact

> **Action GitHub qui téléverse des fichiers** d'un workflow en artefacts, pour les équipes CI.

## Le problème
Les fichiers produits par un job disparaissent à sa fin et ne passent pas d'un job à l'autre.

## Ce que ça fait vraiment
Envoie un fichier, un dossier ou un motif en artefact, avec compression réglable.
Les artefacts sont immuables, avec rétention de 1 à 90 jours.
Renvoie identifiant, URL et empreinte SHA-256.
Une seconde action fusionne des artefacts.

## Comment c'est branché
```mermaid
flowchart TD
  ACT["action.yml"] --> IDX["src/upload/index.ts"]
  IDX --> IN["input-helper.ts"]
  IDX --> UP["upload-artifact.ts"]
  UP --> SE["shared/search.ts"]
  UP --> SH["shared/upload-artifact.ts"]
  MER["merge-artifacts.ts"] --> SH
```

## Essayer
Aucune commande shell : ajouter l'étape au workflow.
```yaml
- uses: actions/upload-artifact@v7
  with:
    name: my-artifact
    path: path/to/artifact/
```

## Coût et pièges
Stockage soumis au quota GitHub ; 500 artefacts maximum par job.
Les permissions de fichiers se perdent (utiliser `tar`). Plusieurs jobs ne peuvent pas écrire le même artefact.

## Ce que ce n'est pas
Pas un registre de modèles ni un stockage durable.
Le dépôt n'accepte pas de contributions.

## Alternatives
- actions/download-artifact : complément pour récupérer les artefacts, pas un substitut.

## Pour toi
À adopter : brique standard pour conserver rapports de tests ou métriques dans un pipeline MLOps sur GitHub.

