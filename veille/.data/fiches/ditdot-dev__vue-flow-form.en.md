# ditdot-dev/vue-flow-form

> **Vue 3 component for conversational forms with conditional logic, for web developers.**

## The problem
A long classic form is discouraging. Chaining questions one by one with branches requires custom code.

## What it actually does
`FlowForm` receives a list of `QuestionModel` and a `LanguageModel`.
It displays each question with the component matching its type, text or multiple choice for example.
CSS themes are provided, and CDN use without a build is possible.

## How it is wired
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

## Trying it
```bash
npm install @ditdot-dev/vue-flow-form --save
```

## Cost and gotchas
Free. Version 2 is for Vue 3 only. The last push dates from July 2024.

## What it is not
It is not a survey service: collecting and storing the answers remains to be written.

## Alternatives
No alternative named in the README.

## For you
Skip it, as it is a web interface component; only useful for a Vue collection front end.
