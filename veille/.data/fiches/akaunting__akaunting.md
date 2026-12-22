---
schema: 1
depot: akaunting/akaunting
source_readme_sha: e781d24376a4eda5
ecrite_le: 2026-12-22
nature: service
deploiement: compilation
prerequis: [Node]
cout: freemium
maturite: éprouvé
gouvernance: entreprise
alertes: [licence à vérifier]
verdict: ignorer
---

# akaunting/akaunting

> **Comptabilité en ligne auto-hébergeable**, pour petites entreprises et indépendants.

## Le problème
Suivre factures, achats et banque sans logiciel dédié devient vite confus.

## Ce que ça fait vraiment
Application Laravel et VueJS : clients, factures, encaissement par portail client ou module de paiement, achats, banque, rapports, imports et exports.
API REST et modules installables depuis une boutique d'applications.

## Comment c'est branché
```mermaid
flowchart TD
  U["Utilisateur"] --> IDX["index.php"]
  IDX --> KER["Kernel.php"]
  KER --> SALES["Controllers/Sales"]
  KER --> PORTAL["Controllers/Portal"]
  PORTAL --> PAY["PaymentController.php"]
  SALES --> DB["Base de donnees"]
```

## Essayer
```bash
git clone https://github.com/akaunting/akaunting.git
composer install ; npm install ; npm run dev
php artisan install --db-name="akaunting" --db-username="root" --db-password="pass" --admin-email="admin@company.com" --admin-password="123456"
```

## Coût et pièges
PHP 8.1+ et Node 18 ou 20 (pas 21+). La racine web doit être celle du projet, pas `public`.
Changer le mot de passe d'exemple.

## Ce que ce n'est pas
La boutique d'extensions fait partie du modèle : tout n'est pas forcément gratuit.
La licence n'est pas identifiée par GitHub.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer sauf besoin de tenir ta propre comptabilité : aucun apport pour la data ou le MLOps.

