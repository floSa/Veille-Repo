---
schema: 1
depot: yannh/kubeconform
source_readme_sha: 13f6a9e624d8982f
ecrite_le: 2026-12-19
nature: outil
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: [mainteneur unique]
verdict: adopter
---

# yannh/kubeconform

> Validateur rapide de manifestes Kubernetes contre des schémas JSON, pour CI et usage local.

## Le problème
Un manifeste Kubernetes invalide n'est détecté qu'au déploiement, ce qui casse la livraison.

## Ce que ça fait vraiment
Lit fichiers, dossiers ou stdin, identifie chaque ressource et la valide en parallèle contre des schémas JSON (distants, locaux ou CRD convertis), mis en cache. Options : `-strict`, `-skip`, `-reject`, `-ignore-missing-schemas`. Sortie text, json, junit, pretty ou tap. Le README annonce 6,7 s contre 35 s pour kubeval sur un gros jeu de fichiers.

## Comment c'est branché
```mermaid
flowchart TD
  U["CLI user"] --> CLI["main.go"]
  CLI --> CFG["config.go"]
  CLI --> DISC["Resource discovery"]
  CLI --> VAL["validator.go"]
  VAL --> REG["registry.go"]
  REG --> CACHE["Schema cache"]
  CLI --> OUT["output.go"]
```

## Essayer
```bash
brew install kubeconform
kubeconform fixtures/valid.yaml
kubeconform -summary -output json fixtures/invalid.yaml
kubeconform -summary -n 16 fixtures
```

## Coût et pièges
Gratuit. Télécharge par défaut les schémas depuis un dépôt GitHub : prévoir un cache ou des schémas locaux hors ligne. Les CRD absents du catalogue doivent être convertis à la main.

## Ce que ce n'est pas
Ne remplace pas les validations côté serveur de Kubernetes ; pour cela, `kubectl --dry-run=server`. L'interface en tant que module Go n'est pas jugée stable.

## Alternatives
Kubeval : l'outil dont il s'inspire, beaucoup plus lent selon le README.

## Pour toi
À adopter : une ligne dans ta CI attrape les manifestes cassés avant de déployer tes services de modèles.

