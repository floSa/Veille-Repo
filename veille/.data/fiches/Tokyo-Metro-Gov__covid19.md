---
schema: 1
depot: Tokyo-Metro-Gov/covid19
source_readme_sha: 6c31a5f42fe7e2ad
ecrite_le: 2026-12-19
nature: app
deploiement: autre
prerequis: [Node]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: [archivé, dernier commit ancien]
verdict: ignorer
---

# Tokyo-Metro-Gov/covid19

> Site officiel de Tokyo affichant des graphiques de suivi du COVID-19, aujourd'hui archivé.

## Le problème
Informer le public de Tokyo sur l'évolution des indicateurs COVID-19 avec un site ouvert et contributif.

## Ce que ça fait vraiment
Le README (en japonais) renvoie à des documents sur la contribution, les principes d'action, les traductions et les sites dérivés. D'après le code, un site Nuxt affiche des graphiques Chart.js à partir de `data/data.json`, avec des convertisseurs générés, plusieurs langues et un déploiement Firebase.

## Comment c'est branché
```mermaid
flowchart TD
  A["data/data.json"] --> B["DataRepository.ts"]
  C["generateDataConverters.ts"] --> D["convertData.ts"]
  D --> B
  B --> E["CardsFeatured.vue"]
  E --> F["TimeBarChart.vue"]
  G["nuxt.config.ts"] --> H["pages/index.vue"]
```

## Essayer
```bash
# Aucune commande dans le README : voir les « informations pour développeurs ».
```

## Coût et pièges
Gratuit. Le dépôt est archivé, dernier push en juin 2023 : les données ne sont plus mises à jour. Le build Nuxt demande Node, dont la version n'est pas donnée dans le README.

## Ce que ce n'est pas
Pas un jeu de données maintenu ni un outil réutilisable tel quel : c'est un site figé dans le temps.

## Alternatives
Aucune alternative nommée dans le README (des sites dérivés sont mentionnés sans nom).

## Pour toi
Ignorer : archivé et sans données vivantes ; à peine utile comme exemple de tableau de bord Nuxt.

