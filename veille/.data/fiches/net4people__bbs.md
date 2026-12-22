---
schema: 1
depot: net4people/bbs
source_readme_sha: 268eb9728eab8ea5
ecrite_le: 2026-12-22
nature: doc
deploiement: rien à installer
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: [licence non déclarée]
verdict: ignorer
---

# net4people/bbs

> **Forum multilingue** sur GitHub pour chercheurs et développeurs étudiant la censure d'Internet.

## Le problème
Les informations techniques sur les blocages sont dispersées et cloisonnées par la langue.

## Ce que ça fait vraiment
Les discussions sont des issues GitHub, écrites dans la langue de son choix et traduites.
Le script `backup.py` les archive dans une base SQLite.

## Comment c'est branché
```mermaid
flowchart TD
  readme["README.md"] --> issues["Issues GitHub"]
  issues --> backup["backup.py"]
  req["requirements.txt"] --> backup
  backup --> db["base sqlite3"]
  db --> arch["archive.org"]
```

## Essayer
```bash
./backup.py -u username:token net4people/bbs net4people_bbs.sqlite3
```

## Coût et pièges
Gratuit ; la sauvegarde demande un jeton d'accès personnel GitHub.

## Ce que ce n'est pas
Ce n'est pas un logiciel de contournement, mais un lieu de discussion.
Les messages ne sont pas des publications relues.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer sauf étude de la censure réseau ; l'export des issues pourrait alors servir de corpus, sous réserve de droits.

