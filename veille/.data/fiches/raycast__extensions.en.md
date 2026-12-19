# raycast/extensions

> Repository of all the Raycast Store extensions, for anyone who wants to publish one.

## The problem
Raycast drives tools from the keyboard, but each tool needs an extension that someone has written and shared.

## What it actually does
The README is very short. It says the repository contains the Raycast Store extensions, with documentation and examples for extending Raycast in React. The detail (commands, structure) is not documented here; it points to developers.raycast.com.

## How it is wired
Simplified diagram based on the fiche, no diagram supplied.
```mermaid
flowchart TD
  A["Développeur"] --> B["Extension (React)"]
  B --> C["Dépôt raycast/extensions"]
  C --> D["Store Raycast"]
  D --> E["Utilisateur Raycast"]
```

## Trying it
```bash
# Aucune commande documentée dans le README : voir https://developers.raycast.com
```

## Cost and gotchas
The Raycast application is required to use the extensions: the fiche says nothing more about its cost or platform. The repository has more than 1,600 open issues.

## What it is not
Not a standalone application: it is the catalogue of extensions, not Raycast itself.

## Alternatives
No alternative named in the README.

## For you
Watch: useful only if you already use Raycast and want to plug your tools into it, otherwise of no interest.
