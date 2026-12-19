---
schema: 1
depot: Vxtzq/CrowdGPT
source_readme_sha: 9f5f3a3129436788
ecrite_le: 2026-12-19
nature: app
deploiement: autre
prerequis: [GPU, compte à créer, version de Python]
cout: gratuit
maturite: expérimental
gouvernance: une personne
alertes: [licence copyleft, mainteneur unique, dépend d'un SaaS]
verdict: surveiller
---

# Vxtzq/CrowdGPT

> Client d'entraînement collaboratif d'un modèle de langage sur les ordinateurs de volontaires.

## Le problème
Entraîner un modèle de langage coûte cher en GPU, et seules quelques organisations peuvent le faire.

## Ce que ça fait vraiment
Le client demande une tâche au coordinateur, s'associe à un volontaire de matériel équivalent, télécharge Crowd-v1.6 (658 M de paramètres), entraîne sur la même tranche de données, puis envoie son delta de poids. Le coordinateur compare les deux deltas et fusionne. Le client n'exécute jamais de code reçu.

## Comment c'est branché
Schéma simplifié d'après la fiche, sans diagramme fourni.

```mermaid
flowchart LR
    C["client.py"] --> K["Coordinateur CrowdGPT-Server"]
    K --> T["Tâche et paire de volontaires"]
    H["Hugging Face"] --> C
    C --> D["Delta de poids"]
    D --> K
    K --> M["Modèle global"]
```

## Essayer
```bash
curl -sSL https://raw.githubusercontent.com/Vxtzq/CrowdGPT/main/install.sh | bash
crowdgpt --login --user NAME
crowdgpt --headless
crowdgpt --web --no-browser
```

## Coût et pièges
Environ 8 Go de disque, 1,4 Go de RAM pour la table engram ; GPU NVIDIA, AMD, Intel ou Apple recommandé, CPU très lent. Électricité à ta charge. Dépend d'un coordinateur dans un autre dépôt.

## Ce que ce n'est pas
Pas un outil pour entraîner ton propre modèle : tu prêtes du calcul. Benchmarks sur l'anglais général, pas sur le raisonnement.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À surveiller : idée d'entraînement distribué intéressante, mais modèle petit, coordinateur tiers et projet jeune.

