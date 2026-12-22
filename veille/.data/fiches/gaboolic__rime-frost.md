---
schema: 1
depot: gaboolic/rime-frost
source_readme_sha: f517a2043b3321e1
ecrite_le: 2026-12-22
nature: dataset
deploiement: rien à installer
prerequis: [service tiers]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence copyleft]
verdict: ignorer
---

# gaboolic/rime-frost

> Configuration et dictionnaires pinyin nettoyés pour le moteur de saisie Rime.

## Le problème
Les dictionnaires existants ont des fréquences faussées et des mots inutiles. Les candidats proposés à la frappe en chinois sont alors mal classés.

## Ce que ça fait vraiment
Il part de rime-ice, retire les entrées parasites et recalcule les fréquences sur un corpus de 745 millions de caractères. Il propose pinyin complet, double pinyin, codes auxiliaires et filtres Lua. L'auteur renvoie à une évaluation reproductible.

## Comment c'est branché
```mermaid
flowchart TD
  D["default.yaml"] --> S["rime_frost.schema.yaml"]
  S --> RD["rime_frost.dict.yaml"]
  RD --> CN["cn_dicts/base.dict.yaml"]
  S --> L["lua filtres"]
  P["others/program"] --> CN
```

## Essayer
```bash
git clone --depth 1 https://github.com/gaboolic/rime-frost Rime
cd ~/Library/Rime && git pull
```

## Coût et pièges
Gratuit, mais il faut un frontal Rime. Cloner dans le dossier de configuration peut écraser un réglage existant.

## Ce que ce n'est pas
Ce n'est pas un moteur de saisie autonome. Il ne sert qu'à écrire en chinois.

## Alternatives
- 雾凇拼音 : la base d'origine, avec des réglages proches.

## Pour toi
À ignorer sauf si vous tapez en chinois ou étudiez la pondération d'un lexique par fréquence.

