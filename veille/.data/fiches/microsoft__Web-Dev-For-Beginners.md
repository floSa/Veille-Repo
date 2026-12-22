---
schema: 1
depot: microsoft/Web-Dev-For-Beginners
source_readme_sha: 6c128e5e226b88ad
ecrite_le: 2026-12-22
nature: doc
deploiement: rien à installer
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: []
verdict: ignorer
---

# microsoft/Web-Dev-For-Beginners

> **Cours de 12 semaines** sur les bases du web, par projets, pour débutants et enseignants.

## Le problème
Un débutant en web ne sait pas par où commencer ni comment vérifier qu'il a compris.

## Ce que ça fait vraiment
24 leçons en HTML, CSS et JavaScript avec projets : terrarium, jeu de frappe, extension de navigateur, jeu spatial, application bancaire.
Chaque leçon a des quiz avant et après, un devoir et un défi.
Un projet d'assistant IA et de nombreuses traductions complètent le tout.

## Comment c'est branché
```mermaid
flowchart TD
  start["1-getting-started-lessons"] --> js["2-js-basics"]
  js --> terra["3-terrarium"]
  terra --> game["6-space-game"]
  game --> bank["7-bank-project"]
  bank --> ai["10-ai-framework-project"]
  quiz["quiz-app"] --> js
```

## Essayer
```bash
git clone https://github.com/microsoft/Web-Dev-For-Beginners.git
```

## Coût et pièges
Gratuit sous MIT. Codespaces et les services Azure évoqués peuvent avoir leurs propres quotas ou coûts.

## Ce que ce n'est pas
Volontairement sans framework JavaScript. Ce n'est pas un cours de data ni d'IA, malgré les renvois vers d'autres programmes Microsoft.

## Alternatives
Aucun dépôt alternatif nommé dans le README.

## Pour toi
Niveau débutant web, loin du travail data et MLOps : à transmettre à quelqu'un qui démarre, pas à suivre.

