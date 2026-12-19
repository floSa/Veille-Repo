---
schema: 1
depot: EthanYoQ/Pagekin
source_readme_sha: c4df50ddd974aeb9
ecrite_le: 2026-12-19
nature: app
deploiement: binaire
prerequis: [clé d'API]
cout: clé d'API à ta charge
maturite: utilisable
gouvernance: une personne
alertes: [licence copyleft, mainteneur unique, télémétrie]
verdict: ignorer
---

# EthanYoQ/Pagekin

> Logiciel libre de bureau pour écrire des romans longs avec une IA qui propose et laisse l'auteur trancher.

## Le problème
Les générateurs de romans écrasent le texte de l'auteur et perdent le fil : personnages, indices et intrigues se contredisent au fil des chapitres.

## Ce que ça fait vraiment
Plan par chapitre, état des personnages et relations par chapitre, fils narratifs avec échéance, contexte recomposé à chaque chapitre au lieu d'une conversation qui s'allonge, base de connaissances avec recherche. Les retouches se comparent paragraphe par paragraphe et l'auteur choisit. Données en local (dossier plus SQLite). Modèles : OpenAI compatible, Responses, Gemini, Anthropic, ou Ollama en local. Interface en chinois, anglais et japonais.

## Comment c'est branché
Schéma simplifié d'après la fiche, sans diagramme fourni.
```mermaid
flowchart TD
  A[Application de bureau] --> B[Dossier d'œuvre et SQLite]
  A --> C[Blueprint chapitres]
  A --> D[État personnages et fils]
  A --> E[Recherche et reclassement]
  A --> F[Modèle choisi ou Ollama]
```

## Essayer
```bash
winget install --id EthanYoQ.Pagekin --exact --source winget
```
Pour macOS ou Linux, télécharger l'installeur depuis les Releases.

## Coût et pièges
Gratuit ; appels aux modèles facturés par le fournisseur, gratuits avec Ollama. Le texte et les réglages pertinents partent vers le modèle configuré. Installeurs non signés (Windows, Mac ad hoc, deb). Un programme d'amélioration optionnel envoie chaque semaine des statistiques d'usage anonymes.

## Ce que ce n'est pas
Pas un générateur en un clic. Pas hors ligne tant que le modèle, la recherche vectorielle et le reclassement ne sont pas locaux.

## Alternatives
Aucune alternative citée dans le README.

## Pour toi
À ignorer : outil d'écriture de fiction sans lien avec data / IA / MLOps ; seule sa gestion d'état par chapitre inspire pour des agents à long contexte.

