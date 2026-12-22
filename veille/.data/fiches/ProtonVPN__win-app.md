---
schema: 1
depot: ProtonVPN/win-app
source_readme_sha: 5274fdfcf2e98b7e
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [compte à créer, service tiers]
cout: freemium
maturite: éprouvé
gouvernance: entreprise
alertes: [licence copyleft, dépend d'un SaaS]
verdict: ignorer
---

# ProtonVPN/win-app

> **Client Windows** officiel de Proton VPN, publié pour ses utilisateurs gratuits ou payants.

## Le problème
Utiliser le VPN Proton sous Windows demande un client qui gère tunnel, pare-feu et fuites DNS.
Publier le code permet de le vérifier.

## Ce que ça fait vraiment
Interface WPF et service Windows en C# et C++.
OpenVPN avec adaptateur TAP maintient le tunnel.
Un pilote noyau gère le split tunneling et bloque les fuites DNS.
Des composants d'évènements statistiques sont présents.

## Comment c'est branché
```mermaid
flowchart TD
  C["src/Client"] --> A["src/Api"]
  C --> S["src/StatisticalEvents"]
  C --> O["src/OperatingSystems"]
  O --> N["Setup/Native"]
  O --> T["Setup/tap"]
  I["Setup.x64.iss"] --> N
```

## Essayer
Aucune commande documentée dans le README : télécharger la version stable, ou voir BUILD pour compiler.

## Coût et pièges
Compte Proton obligatoire ; certaines fonctions sont payantes.
Licence GPL-3.0.

## Ce que ce n'est pas
Ce n'est pas un client VPN générique : il ne sert que Proton VPN.
L'inscription se fait sur le site, pas dans l'application.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer côté travail : utilitaire de poste sans rapport avec la data.

