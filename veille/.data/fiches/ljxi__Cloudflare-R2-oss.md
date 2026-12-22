---
schema: 1
depot: ljxi/Cloudflare-R2-oss
source_readme_sha: 2b494effa875a78b
ecrite_le: 2026-12-22
nature: service
deploiement: SaaS
prerequis: [compte à créer]
cout: freemium
maturite: utilisable
gouvernance: une personne
alertes: [licence non déclarée, mainteneur unique, dépend d'un SaaS, dernier commit ancien]
verdict: ignorer
---

# ljxi/Cloudflare-R2-oss

> **Disque en ligne sur Cloudflare R2 et Pages, avec droits par dossier.**

## Le problème
Un bucket R2 n'offre pas d'interface de partage avec comptes et permissions.
Écrire la sienne prend du temps.

## Ce que ça fait vraiment
Une page statique appelle des fonctions Cloudflare Pages qui lisent et écrivent dans le bucket.
Les comptes et leurs dossiers autorisés sont définis en variables d'environnement, avec un accès invité.
C'est une version chinoise modifiée de FlareDrive.

## Comment c'est branché
```mermaid
flowchart TD
  IDX["index.html"] --> CH["api/children"]
  IDX --> WI["api/write/items"]
  WI --> AU["utils/auth.ts"]
  CH --> BU["utils/bucket.ts"]
  RAW["functions/raw"] --> BU
```

## Essayer
Aucune commande documentée : forker, créer un bucket R2, connecter Cloudflare Pages, définir `PUBURL` et les comptes, lier le bucket sous `BUCKET`.

## Coût et pièges
Compte Cloudflare requis, facturation R2 à ta charge au-delà du gratuit.
Mots de passe dans les noms de variables et bucket public ; une virgule en trop ouvre tous les dossiers.

## Ce que ce n'est pas
Pas un stockage privé sécurisé.
Pas de licence, et dépôt sans mise à jour depuis plus d'un an.

## Alternatives
longern/FlareDrive : projet d'origine dont celui-ci est dérivé.

## Pour toi
À ignorer : sans licence et avec une authentification fragile, mieux vaut ne pas y déposer de données.

