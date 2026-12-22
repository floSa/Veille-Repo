---
schema: 1
depot: github/github-ldap
source_readme_sha: 7b82f2090290ba2a
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [service tiers]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: []
verdict: ignorer
---

# github/github-ldap

> **Gem Ruby** qui simplifie Net::LDAP pour authentifier des utilisateurs contre un annuaire.

## Le problème
Net::LDAP est bas niveau : vérifier un mot de passe ou un groupe demande beaucoup de code.

## Ce que ça fait vraiment
Se configure avec hôte, port, chiffrement et attribut d'identifiant.
Vérifie une connexion par `valid_login?` et l'appartenance à des groupes par `is_member?`.
Exploite les attributs virtuels de certains serveurs.
Les tests couvrent les variantes classique, Active Directory et récursive.

## Comment c'est branché
```mermaid
flowchart TD
  spec["github-ldap.gemspec"] --> entry["lib/github/ldap.rb"]
  entry --> lib["lib/github"]
  tests["test/domain_test.rb"] --> lib
  sup["test/support"] --> tests
  ci["script/cibuild-openldap"] --> sup
```

## Essayer
```bash
gem install github-ldap
```

## Coût et pièges
Nécessite Ruby et un serveur LDAP. Le chiffrement est désactivé par défaut : l'activer (`ssl` ou `tls`).
Des identifiants administrateur sont recommandés.

## Ce que ce n'est pas
Pas un serveur LDAP ni un fournisseur d'identité.
Rien pour Python : la gem est propre à Ruby.

## Alternatives
Aucune citée dans le README.

## Pour toi
Ignorer : Ruby seulement, hors d'une pile data en Python.

