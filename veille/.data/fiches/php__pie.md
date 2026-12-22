---
schema: 1
depot: php/pie
source_readme_sha: 92ffb72d898145b1
ecrite_le: 2026-12-22
nature: outil
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: fondation
alertes: []
verdict: ignorer
---

# php/pie

> **Installateur** officiel d'extensions PHP, successeur de PECL, utilisé à la manière de Composer.

## Le problème
PECL est déprécié.
Compiler et activer une extension PHP à la main est répétitif.

## Ce que ça fait vraiment
Résout le paquet et ses dépendances, télécharge les sources, compile avec `phpize`, installe et active.
Sous Windows, utilise des DLL précompilées.
Détecte les extensions manquantes d'un projet et permet d'en installer plusieurs d'un coup.

## Comment c'est branché
```mermaid
flowchart TD
  A["bin/pie"] --> B["InstallCommand.php"]
  B --> E["src/ComposerIntegration"]
  E --> G["src/Downloading"]
  G --> H["Building/UnixBuild.php"]
  H --> I["Installing/UnixInstall.php"]
  I --> J["Installing/Ini"]
```

## Essayer
```bash
curl -fL --output /tmp/pie.phar https://github.com/php/pie/releases/latest/download/pie.phar \
  && gh attestation verify --owner php /tmp/pie.phar \
  && sudo mv /tmp/pie.phar /usr/local/bin/pie \
  && sudo chmod +x /usr/local/bin/pie
pie install asgrim/example-pie-extension
```

## Coût et pièges
Gratuit. PHP 8.1 minimum pour lancer PIE ; l'installation peut demander les droits administrateur.
En environnement non interactif, préciser `--select` pour chaque extension manquante.

## Ce que ce n'est pas
N'installe pas de bibliothèques PHP dans un projet : c'est le rôle de Composer.

## Alternatives
Aucune nommée dans le README hormis PECL, déprécié.

## Pour toi
À ignorer hors PHP : l'outil ne sert qu'à gérer des extensions de ce langage.

