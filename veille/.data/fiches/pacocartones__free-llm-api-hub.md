---
schema: 1
depot: pacocartones/free-llm-api-hub
source_readme_sha: affe9e8cc9d6f132
ecrite_le: 2026-12-19
nature: dataset
deploiement: rien à installer
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: []
verdict: adopter
---

# pacocartones/free-llm-api-hub

> Jeu de données vérifié et daté des API de modèles gratuites : offres, quotas, pièges.

## Le problème
Les listes d'API LLM gratuites vieillissent vite : les quotas changent et les offres « gratuites » deviennent payantes sans prévenir.

## Ce que ça fait vraiment
Un fichier `data/providers.json`, validé par schéma, décrit 95 fournisseurs (texte, voix, vectorisation, reranking, OCR, image). Chaque ligne a une date de vérification et un lien vers la doc officielle. Le README classe un top par score, des collections par contrainte (sans carte, sans téléphone, commercial) et une liste « notamment non gratuit ». Un widget, une API JSON statique et un serveur MCP sont fournis.

## Comment c'est branché
```mermaid
flowchart LR
    A["data/providers.json"] --> B["Validation par schéma en CI"]
    A --> C["README généré"]
    A --> D["API JSON statique"]
    A --> E["Serveur MCP npm"]
    A --> F["Site freellmapihub.com : dépôt privé"]
```

## Essayer
```bash
curl -s https://raw.githubusercontent.com/pacocartones/free-llm-api-hub/main/data/providers.json \
  | jq -r '.providers[]
      | select(.category=="ongoing" and .card_required==false and .phone_required==false)
      | .name'
```

## Coût et pièges
Gratuit. Il est communautaire et non affilié aux fournisseurs : les conditions changent sans préavis, il faut vérifier chez eux. Le site est dans un dépôt privé. Les mises à jour sont en partie assistées par IA, ce que le dépôt déclare.

## Ce que ce n'est pas
Ce n'est pas un proxy ni une garantie : il ne fournit aucun accès aux modèles, seulement des références. « Vérifié » a des limites, détaillées dans la méthodologie.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À adopter : excellent pour choisir une API gratuite à prototyper, avec dates, sources et pièges, sous licence MIT et exploitable par machine.

