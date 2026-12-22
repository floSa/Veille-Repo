---
schema: 1
depot: thedevdojo/wave
source_readme_sha: 21a092bec7afc0de
ecrite_le: 2026-12-22
nature: app
deploiement: autre
prerequis: [service tiers]
cout: gratuit
maturite: utilisable
gouvernance: entreprise
alertes: []
verdict: ignorer
---

# thedevdojo/wave

> **Socle SaaS sur Laravel** avec comptes, abonnements et administration déjà prêts.

## Le problème
Chaque SaaS recommence authentification, facturation, rôles et interface d'administration.

## Ce que ça fait vraiment
Fournit profils, abonnements, rôles, notifications, blog, API, thèmes et extensions.
Facturation par Stripe ou Paddle.
Administration des utilisateurs et plans avec Filament.
Front fourni par le thème `anchor`.

## Comment c'est branché
```mermaid
flowchart TD
  ROUTE["routes/web.php"] --> THEME["themes/anchor"]
  PROV["AppServiceProvider.php"] --> WSP["WaveServiceProvider.php"]
  WSP --> WAVE["Wave.php"]
  WSP --> PLUG["PluginManager.php"]
  STR["Stripe.php"] --> WAVE
  ADM["AdminPanelProvider.php"] --> USR["UserResource.php"]
```

## Essayer
Aucune commande documentée dans le README : installateur automatique ou installation manuelle, décrits dans la documentation.

## Coût et pièges
Gratuit (MIT). Besoin réel : PHP et Laravel. Stripe ou Paddle prélèvent leurs frais.

## Ce que ce n'est pas
Ce n'est pas un SaaS clé en main : le produit reste à écrire.
Le README ne détaille ni prérequis ni installation.

## Alternatives
Aucune nommée dans le README.

## Pour toi
Ignorer : pile PHP, peu cohérente avec un profil Python pour servir des modèles.

