---
schema: 1
depot: melissawm/open-source-ai-contribution-policies
source_readme_sha: b8e5eed0323cbbf5
ecrite_le: 2026-12-22
nature: liste
deploiement: rien à installer
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: []
verdict: surveiller
---

# melissawm/open-source-ai-contribution-policies

> **Recensement des règles de projets libres sur les contributions générées par IA.**

## Le problème
Avant de soumettre du code écrit avec une IA, il faut retrouver la règle de chaque projet. Elles sont dispersées dans des CONTRIBUTING, des wikis et des annonces.

## Ce que ça fait vraiment
Un grand tableau par projet : lien vers la politique, IA autorisée ou non, divulgation exigée, clause de droit d'auteur, humain dans la boucle, remarques. S'ajoutent des discussions en cours et des références. Le dossier `noss-2026` en tire une présentation.

## Comment c'est branché
Le README porte les données ; les diapositives en reprennent une partie.
```mermaid
flowchart TD
  CS[".codespellrc"] --> README["README.md tableau"]
  README --> BIG["noss-2026/pages/big_list.md"]
  BIG --> SLIDES["noss-2026/slides.md"]
  SLIDES --> PKG["noss-2026/package.json"]
  PKG --> NET["netlify.toml"]
  PKG --> VER["vercel.json"]
```

## Essayer
Aucune commande documentée : la liste se lit dans le README, les ajouts passent par pull request.

## Coût et pièges
Gratuit, sous CC0. Le README prévient que le classement en colonnes est souvent inadéquat : vérifier la politique liée.

## Ce que ce n'est pas
Ce n'est pas une source de vérité ni un avis juridique. Les politiques changent vite et une ligne peut être périmée.

## Alternatives
- chaoss/wg-ai-alignment : liste tenue par un groupe de travail CHAOSS.

## Pour toi
Surveiller, car elle évite de soumettre une contribution assistée par IA à un projet comme dlt ou Kubernetes sans connaître ses conditions.

