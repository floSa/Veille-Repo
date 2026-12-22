---
schema: 1
depot: rainxchzed/Github-Store
source_readme_sha: f2a4f5b099b9440a
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: []
verdict: surveiller
---

# rainxchzed/Github-Store

> **Magasin d'applications** multiplateforme installant les releases GitHub et Forgejo, pour utilisateurs finaux.

## Le problème
Installer un logiciel libre depuis les releases impose de chercher le bon fichier et de suivre les mises à jour à la main.

## Ce que ça fait vraiment
Komi Store découvre des projets sur GitHub, Codeberg et autres forges Forgejo ou Gitea, affiche leurs releases, installe et gère les applications, avec miroirs de téléchargement, collections et 14 langues. Écrit en Kotlin Multiplatform.

## Comment c'est branché
```mermaid
flowchart TD
  A["androidApp"] --> C["composeApp"]
  C --> D["feature/details"]
  C --> S["feature/search"]
  D --> P["core/presentation"]
  S --> P
  P --> M["core/domain"]
  DA["core/data"] --> M
```

## Essayer
```powershell
winget install zed.rainxch.githubstore
```
```bash
brew tap komi-store/komi-store
brew install --cask komi-store
```

## Coût et pièges
Gratuit sous Apache-2.0. Sur macOS, l'application n'est pas notarisée et demande une autorisation manuelle.

## Ce que ce n'est pas
Pas un dépôt vérifié : le projet ne contrôle ni la sûreté ni le contenu des installeurs. Installer depuis lui se fait à ses propres risques.

## Alternatives
Non documenté.

## Pour toi
À surveiller comme confort personnel, mais pas sur un poste professionnel, faute de vérification des binaires installés.

