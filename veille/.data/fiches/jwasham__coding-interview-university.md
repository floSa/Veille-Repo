---
schema: 1
depot: jwasham/coding-interview-university
source_readme_sha: aaa61ce1d4e549f5
ecrite_le: 2026-12-22
nature: doc
deploiement: rien à installer
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: [licence copyleft]
verdict: surveiller
---

# jwasham/coding-interview-university

> **Plan d'étude** de plusieurs mois pour préparer les entretiens d'ingénierie logicielle des grandes entreprises.

## Le problème
Sans diplôme en informatique, on ignore quoi réviser en algorithmique et structures de données avant un entretien technique.

## Ce que ça fait vraiment
Un long README ordonné : complexité, structures de données, tri, graphes, programmation dynamique, réseau, puis des sujets optionnels.
Il renvoie vers vidéos, livres et sites d'exercices, avec des cases à cocher et des implémentations à écrire soi-même.
Traductions dans `translations/`, fiches PDF dans `extras/`, vérification des liens par GitHub Actions.

## Comment c'est branché
```mermaid
flowchart TD
  readme["README.md"] --> translations["translations/"]
  readme --> sheets["extras/cheat sheets/"]
  readme --> external(("External resources"))
  checker["links_checker.yml"] --> readme
  translations --> howto["how-to.md"]
```

## Essayer
```bash
git clone https://github.com/<YOUR_GITHUB_USERNAME>/coding-interview-university.git
cd coding-interview-university
git remote add upstream https://github.com/jwasham/coding-interview-university.git
git remote set-url --push upstream DISABLE
```

## Coût et pièges
Gratuit en soi, mais des livres et un abonnement LeetCode sont conseillés. L'auteur y a passé des mois à raison de 8 à 12 heures par jour et juge que c'était excessif.

## Ce que ce n'est pas
Pas de JavaScript, de HTML/CSS ni de SQL, et rien de spécifique à la data ou au ML. Contenu sous CC-BY-SA : la redistribution impose le même partage.

## Alternatives
Aucun dépôt alternatif nommé dans le README (roadmap.sh est cité comme site).

## Pour toi
À ouvrir seulement si tu prépares un entretien algorithmique ; pour le métier data et MLOps, le programme laisse de côté SQL et le machine learning.

