---
schema: 1
depot: Automaat/lightroom-mcp
source_readme_sha: 99d2f046e86ac3b0
ecrite_le: 2026-12-19
nature: extension
deploiement: npm
prerequis: [Node]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [mainteneur unique]
verdict: ignorer
---

# Automaat/lightroom-mcp

> Serveur MCP qui laisse Claude et d'autres assistants piloter un catalogue Adobe Lightroom Classic.

## Le problème
Trier, noter, mots-clés, retouches et exports d'un grand catalogue photo se font à la main dans Lightroom.

## Ce que ça fait vraiment
Un plug-in Lua dans Lightroom Classic ouvre un serveur local. Le serveur MCP (npm, `.mcpb` ou binaire) relaie des outils : recherche, notes, mots-clés, collections, réglages de développement, masques, import et export. Des groupes d'outils sont à activer, avec mode lecture seule et liste de catalogues autorisés en écriture.

## Comment c'est branché
```mermaid
flowchart LR
    A["Client IA : Claude, Codex, Cursor"] --> B["Serveur MCP npm"]
    B --> C["Plug-in Lua : Lightroom Classic"]
    C --> D["Catalogue photo"]
```
Schéma simplifié d'après la fiche, sans diagramme fourni.

## Essayer
```bash
claude mcp add lightroom -- npx -y @mskalski/lightroom-mcp
codex mcp add lightroom -- npx -y @mskalski/lightroom-mcp
npx -y @mskalski/lightroom-mcp install-plugin
```

## Coût et pièges
Gratuit, mais il faut Lightroom Classic (Adobe, payant) sur macOS ou Windows et Node 20 ou plus. Il faut redémarrer Lightroom puis démarrer le serveur dans le gestionnaire de plug-ins. Le binaire macOS n'est pas signé.

## Ce que ce n'est pas
Pas un outil de retouche automatique indépendant : il pilote Lightroom. Les actions d'écriture modifient réellement le catalogue.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer : utile seulement si tu gères un catalogue Lightroom ; ce n'est pas du travail data, IA ou MLOps, même si le schéma MCP est instructif.

