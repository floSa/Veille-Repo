---
schema: 1
depot: ditdot-dev/vue-flow-form
source_readme_sha: 22c50bd9838da1a0
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: npm
prerequis: [Node]
cout: gratuit
maturite: utilisable
gouvernance: entreprise
alertes: [dernier commit ancien]
verdict: ignorer
---

# ditdot-dev/vue-flow-form

> **Composant Vue 3 de formulaires conversationnels à logique conditionnelle, pour développeurs web.**

## Le problème
Un long formulaire classique décourage. Enchaîner les questions une à une avec des branches demande du code sur mesure.

## Ce que ça fait vraiment
`FlowForm` reçoit une liste de `QuestionModel` et un `LanguageModel`.
Il affiche chaque question avec le composant correspondant à son type, texte ou choix multiple par exemple.
Des thèmes CSS sont fournis, et un usage par CDN sans build est possible.

## Comment c'est branché
```mermaid
flowchart TD
  M["src/main.js"] --> FF["FlowForm.vue"]
  QM["QuestionModel.js"] --> FF
  LM["LanguageModel.js"] --> FF
  FF --> Q["Question.vue"]
  Q --> BT["QuestionTypes/BaseType.vue"]
  BT --> TT["TextType.vue"]
  BT --> MC["MultipleChoiceType.vue"]
```

## Essayer
```bash
npm install @ditdot-dev/vue-flow-form --save
```

## Coût et pièges
Gratuit. Version 2 réservée à Vue 3. Le dernier push date de juillet 2024.

## Ce que ce n'est pas
Ce n'est pas un service de sondage : la collecte et le stockage des réponses restent à écrire.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
Ignorer, car c'est un composant d'interface web ; utile seulement pour un front Vue de collecte.

