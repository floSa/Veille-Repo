---
schema: 1
depot: joy-of-react/project-toast
source_readme_sha: fd41d1a3bb01c5f1
ecrite_le: 2026-12-22
nature: doc
deploiement: npm
prerequis: [Node]
cout: gratuit
maturite: expérimental
gouvernance: une personne
alertes: [licence à vérifier]
verdict: ignorer
---

# joy-of-react/project-toast

> **Exercice de cours** React : construire un composant de notification empilable et accessible.

## Le problème
Les notifications semblent simples mais posent des questions d'état, de clavier et de lecteur d'écran.

## Ce que ça fait vraiment
Projet Parcel à compléter en six exercices : formulaire, aperçu, pile, contexte, accessibilité, hook personnalisé.
Demande la touche Échap pour tout fermer et des attributs ARIA.

## Comment c'est branché
```mermaid
flowchart TD
I["src/index.js"] --> A["App.js"]
A --> P["ToastPlayground"]
P --> S["ToastShelf"]
S --> T["Toast"]
T --> V["VisuallyHidden"]
```

## Essayer
```bash
npm install
npm run dev
```

## Coût et pièges
Vidéos de solution sur la plateforme du cours Joy of React.
Erreurs de rechargement Parcel connues ; supprimer `.parcel-cache` si besoin.

## Ce que ce n'est pas
Pas une bibliothèque de notifications à installer.
Le code de départ est volontairement incomplet.

## Alternatives
Aucune nommée pour les notifications ; le README cite Next.js ou React Router comme cadres en conditions réelles.

## Pour toi
Ignorer sauf si tu apprends React, car ce n'est qu'un support pédagogique.

