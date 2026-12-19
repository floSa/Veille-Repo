---
schema: 1
depot: jfarcand/mirroir-mcp
source_readme_sha: 37e9abd842acc556
ecrite_le: 2026-12-19
nature: outil
deploiement: pip
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [mainteneur unique]
verdict: surveiller
---

# jfarcand/mirroir-mcp

> Serveur MCP qui laisse un agent piloter ton vrai iPhone via la recopie d'écran iPhone de macOS.

## Le problème
Un agent ne peut pas utiliser les apps déjà connectées de ton iPhone ; iOS interdit qu'une app en pilote une autre.

## Ce que ça fait vraiment
Passe par iPhone Mirroring sous macOS 15 pour toucher, écrire, balayer et lire l'écran (OCR local par défaut). 47 outils MCP. Une exploration devient un skill, compilé en rejeu sans modèle pour la CI. Lecture seule par défaut.

## Comment c'est branché
Mermaid d'après le schéma du README, simplifié.

```mermaid
flowchart LR
    A["Agent MCP"] --> M["mirroir"]
    M --> I["iPhone Mirroring"]
    I --> P["Ton iPhone"]
    M --> S["SKILL.md"]
    S --> R["Rejeu compilé sans LLM"]
```

## Essayer
```bash
npx -y mirroir-mcp install
npx -y mirroir-mcp doctor
brew tap jfarcand/tap && brew install mirroir-mcp
```

## Coût et pièges
Gratuit ; il faut un Mac sous macOS 15 et un iPhone connecté. Le mode Relay (bêta annoncée en janvier 2027) passe par un service tiers. Seule requête réseau par défaut : un contrôle de version quotidien.

## Ce que ce n'est pas
Pas une automatisation sans risque : l'agent agit sur ton vrai téléphone. Les actions d'envoi attendent ton accord, mais l'injection de prompt reste possible.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À surveiller : utile pour tester des apps mobiles ou automatiser par agent, mais exige un Mac et de la prudence.

