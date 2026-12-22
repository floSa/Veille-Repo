---
schema: 1
depot: microsoft/msphpsql
source_readme_sha: 56e6c9cdc530fbaa
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: []
verdict: ignorer
---

# microsoft/msphpsql

> **Extensions** PHP officielles de Microsoft pour lire et écrire dans SQL Server et Azure SQL.

## Le problème
PHP ne parle pas nativement à SQL Server sans pilote dédié.

## Ce que ça fait vraiment
Fournit SQLSRV (interface procédurale) et PDO_SQLSRV (interface PDO). Les deux s'appuient sur le pilote ODBC de Microsoft et partagent le code de `source/shared`.

## Comment c'est branché
```mermaid
flowchart TD
  SH["source/shared"] --> S1["source/sqlsrv"]
  SH --> S2["source/pdo_sqlsrv"]
  BD["buildscripts/builddrivers.py"] --> S1
  BD --> S2
  S1 --> T["test/functional"]
  S2 --> T
```

## Essayer
Aucune commande documentée : télécharger les extensions compilées depuis la page Releases, puis ajouter `extension=php_sqlsrv.dll` dans `php.ini`.

## Coût et pièges
Demande PHP 8.3 à 8.5 et le pilote ODBC 17 ou 18. La version thread-safe doit correspondre au serveur web ; SQL Server peut être payant.

## Ce que ce n'est pas
Ni un serveur de base de données ni un ORM. Ne sert qu'aux applications PHP.

## Alternatives
non documenté

## Pour toi
À ignorer sauf application PHP branchée sur SQL Server : en data et IA, on passe plutôt par les pilotes Python.

