---
schema: 1
depot: deusyu/harness-engineering
source_readme_sha: 10cf94182cbef5bf
ecrite_le: 2026-12-22
nature: doc
deploiement: rien à installer
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [mainteneur unique]
verdict: surveiller
---

# deusyu/harness-engineering

> **Dossier d'étude en chinois** sur la conception d'environnements pour agents de code.

## Le problème
Les écrits sur le harness d'agents sont éparpillés, et on ne sait pas quoi appliquer à son propre dépôt.

## Ce que ça fait vraiment
Rassemble notes de concepts, réflexions, une démo Ralph, 40 traductions et des résumés d'articles. Idées centrales : le dépôt comme source de vérité, AGENTS.md comme carte, règles vérifiées par lint, entretien continu. Un script contrôle la cohérence des décomptes.

## Comment c'est branché
```mermaid
flowchart TD
  RD["README.md"] --> AG["AGENTS.md"]
  AG --> CO["concepts/"]
  AG --> WK["works/ traductions"]
  CO --> PR["practice/01-ralph-demo"]
  HK[".githooks/pre-commit"] --> CC["check-consistency.sh"]
```

## Essayer
```bash
git config core.hooksPath .githooks
bash scripts/check-consistency.sh
```

## Coût et pièges
Lecture gratuite. Le texte est surtout en chinois (une version anglaise est liée). Les chiffres rapportés viennent d'OpenAI et ne sont pas reproduits ici.

## Ce que ce n'est pas
Ce n'est ni un outil ni un framework d'agents. Les traductions ne remplacent pas les articles d'origine.

## Alternatives
- snarktank/ralph : boucle d'agent concrète à essayer directement.

## Pour toi
Bonne matière si tu construis avec des agents de code : la liste d'articles et les garde-fous mécaniques se réutilisent.

