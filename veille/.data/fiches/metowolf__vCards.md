---
schema: 1
depot: metowolf/vCards
source_readme_sha: 771d417dac529786
ecrite_le: 2026-12-22
nature: dataset
deploiement: rien à installer
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: [licence non déclarée, mainteneur unique]
verdict: ignorer
---

# metowolf/vCards

> **Fiches contacts d'entreprises chinoises** avec logos, pour identifier appels et SMS.

## Le problème
Les numéros de banques ou de livreurs apparaissent sans nom ni logo sur le téléphone.

## Ce que ça fait vraiment
Données en YAML et PNG, rangées par catégorie dans `data/`.
Un script TypeScript valide les données et génère les vCard.
Distribution par abonnement CardDAV, profil iOS ou archive.
Auto-hébergement possible.

## Comment c'est branché
```mermaid
flowchart TD
  YAML["data/"] --> DATA["core/data.ts"]
  SCH["schema.ts"] --> DATA
  BUILD["build.ts"] --> DATA
  BUILD --> VC["core/vcard.ts"]
  DOCK["Dockerfile"] --> BUILD
```

## Essayer
```bash
bun install
bun test
```
Commandes destinées aux contributeurs.

## Coût et pièges
Gratuit, mais aucune licence déclarée. L'abonnement CardDAV passe par un serveur tiers (`vcards.metowolf.com`).

## Ce que ce n'est pas
Ce n'est pas un filtre anti-spam.
Les numéros SMS commençant par 106 ne sont pas recensés.

## Alternatives
Aucune nommée dans le README.

## Pour toi
Ignorer : annuaire centré sur la Chine, sans usage pour ton travail.

