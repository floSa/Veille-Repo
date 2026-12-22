---
schema: 1
depot: einaregilsson/Redirector
source_readme_sha: 88f96216a6335bae
ecrite_le: 2026-12-22
nature: extension
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: [dernier commit ancien]
verdict: ignorer
---

# einaregilsson/Redirector

> **Extension** de navigateur qui redirige des URL selon des motifs regex ou à jokers.

## Le problème
Versions mobiles, pages AMP ou liens traceurs imposent des détours qu'on corrige à la main.

## Ce que ça fait vraiment
Applique des règles de redirection saisies par l'utilisateur.
Une page d'options et une popup permettent de les éditer, importer et organiser.
Le README donne des exemples prêts : AMP, Shorts, traçage doubleclick, raccourcis DuckDuckGo.

## Comment c'est branché
```mermaid
flowchart TD
  A["manifest.json"] --> B["js/background.js"]
  B --> C["js/redirect.js"]
  F["redirector.html"] --> G["js/editredirect.js"]
  F --> B
  J["popup.html"] --> B
  K["build.py"] --> A
```

## Essayer
Aucune commande documentée. Installer l'extension depuis la boutique Firefox ou Chrome.

## Coût et pièges
Gratuit. Aucun push depuis juillet 2025 et le README rend hommage à l'auteur disparu.
Des règles regex copiées sans relecture peuvent détourner la navigation.

## Ce que ce n'est pas
Pas un bloqueur de publicité.
L'extension Opera n'est plus distribuée.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer : petit confort de navigation dont la maintenance semble à l'arrêt, sans usage data.

