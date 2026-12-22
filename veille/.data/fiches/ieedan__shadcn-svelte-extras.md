---
schema: 1
depot: ieedan/shadcn-svelte-extras
source_readme_sha: 0be930d8ff56b13d
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: npm
prerequis: [Node]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [mainteneur unique]
verdict: ignorer
---

# ieedan/shadcn-svelte-extras

> **Composants Svelte** prêts à l'emploi en complément de shadcn-svelte.

## Le problème
shadcn-svelte ne couvre pas des composants courants comme le chat, le recadrage d'image ou l'arbre de fichiers.

## Ce que ça fait vraiment
Propose chat, code, sélecteur d'émojis, dépôt de fichiers, saisie de date en langage naturel, terminal et autres.
Les composants sont copiés dans ton projet avec jsrepo.
Un site de démonstration documente chacun.

## Comment c'est branché
```mermaid
flowchart TD
  CT["content/components"] --> V[".velite"]
  V --> R["src/routes"]
  L["src/lib"] --> R
  J["jsrepo.config.ts"] --> O[".jsrepo/outputs"]
  O --> L
  M["messages"] --> R
```

## Essayer
```bash
jsrepo init @ieedan/shadcn-svelte-extras
jsrepo add button
```

## Coût et pièges
Gratuit, MIT. Demande un projet Svelte et jsrepo. Le code copié est ensuite à maintenir par toi.

## Ce que ce n'est pas
Pas une dépendance mise à jour automatiquement ni un produit officiel de shadcn-svelte.

## Alternatives
- shadcn-svelte : la base que ces composants complètent.

## Pour toi
Ignorer sauf si tu bâtis une interface de chat en Svelte, pour laquelle le composant dédié ferait gagner du temps.

