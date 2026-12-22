---
schema: 1
depot: jasonku09/grill-with-ui
source_readme_sha: 1aeca5987ccbcbe5
ecrite_le: 2026-12-22
nature: extension
deploiement: autre
prerequis: [Node]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [mainteneur unique]
verdict: surveiller
---

# jasonku09/grill-with-ui

> **Skill d'agent** qui déplace l'interrogatoire de conception du terminal vers une page web locale.

## Le problème
Un long entretien de conception dans le terminal se perd vite et impose de répondre dans l'ordre.
Discuter un point précis casse le fil des autres questions.

## Ce que ça fait vraiment
L'agent pose des questions en cartes avec options et recommandation, auxquelles on répond dans n'importe quel ordre.
Un seul bouton envoie tout ; chaque question a son fil, et « Visualize » dessine un prototype.
Un script Node modifie `state.json` par petits correctifs pour épargner le contexte, puis l'agent rédige un document de conception.

## Comment c'est branché
```mermaid
flowchart TD
  a1["SKILL.md"] --> b1["server.mjs"]
  b1 --> b2["page.html"]
  b3["markdown.mjs"] --> b2
  a2["visual-brief.md"] --> a1
  c3["test/server.test.mjs"] --> b1
```

## Essayer
```bash
git clone https://github.com/jasonku09/grill-with-ui ~/Projects/grill-with-ui
ln -s ~/Projects/grill-with-ui ~/.claude/skills/grill-with-ui
node --test test/server.test.mjs
```

## Coût et pièges
Node 20+ et un agent avec accès shell ; les jetons de l'agent restent à ta charge.
En mode `--lan`, l'URL avec jeton donne accès à la session : la traiter comme un mot de passe.

## Ce que ce n'est pas
Ce n'est pas une application autonome : sans agent à l'écoute, les envois restent en file.
Projet récent, créé en septembre 2026.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À surveiller : utile pour cadrer l'architecture d'un pipeline avec ton agent, et assez petit (sans dépendance) pour être relu avant usage.

