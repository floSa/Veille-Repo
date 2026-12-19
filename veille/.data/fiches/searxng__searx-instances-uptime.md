---
schema: 1
depot: searxng/searx-instances-uptime
source_readme_sha: f44971852f37ee69
ecrite_le: 2026-12-19
nature: service
deploiement: SaaS
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [dépend d'un SaaS]
verdict: ignorer
---

# searxng/searx-instances-uptime

> Page de suivi de disponibilité des instances publiques SearXNG, construite avec Upptime sur GitHub.

## Le problème
Savoir quelles instances publiques du métamoteur SearXNG sont en ligne et à quelle vitesse elles répondent.

## Ce que ça fait vraiment
Un tableau de statut généré par Upptime : chaque instance est testée par des GitHub Actions, les pannes deviennent des tickets, et la page de statut est servie par GitHub Pages. Le tableau affiche l'état, le temps de réponse (jour, semaine, mois, année) et la disponibilité. README tronqué après quelques lignes, car il ne décrit plus l'outil.

## Comment c'est branché
Schéma simplifié d'après la fiche, sans diagramme fourni.

```mermaid
flowchart TD
  A["GitHub Actions"] --> B["Sondes par instance .yml"]
  B --> C["Issues, incidents"]
  B --> D["api/ JSON de temps de réponse"]
  D --> E["Page de statut GitHub Pages"]
```

## Essayer
Aucune commande documentée : le README dit qu'Upptime permet d'avoir son propre suivi gratuit à partir d'un dépôt GitHub.

## Coût et pièges
Gratuit, mais lié à GitHub (Actions, Issues, Pages). Le contenu du README change à chaque vérification.

## Ce que ce n'est pas
Pas SearXNG lui-même, ni un outil à installer : une page de statut. Le statut affiché « panne partielle » est un instantané.

## Alternatives
- Upptime : l'outil sur lequel il repose, utilisable pour ton propre suivi.

## Pour toi
Ignorer : simple tableau de disponibilité, utile seulement pour choisir une instance SearXNG publique ; Upptime peut inspirer un suivi de services.

