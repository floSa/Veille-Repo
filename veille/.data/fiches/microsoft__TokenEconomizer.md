---
schema: 1
depot: microsoft/TokenEconomizer
source_readme_sha: bb8f46972b7a67ff
ecrite_le: 2026-12-19
nature: extension
deploiement: autre
prerequis: [version de Python]
cout: gratuit
maturite: utilisable
gouvernance: entreprise
alertes: []
verdict: surveiller
---

# microsoft/TokenEconomizer

> Plugin pour agents de code qui réduit leur coût en apprenant des sessions passées d'un dépôt.

## Le problème
Un agent de code repaie à chaque tour ses instructions, tous ses outils chargés et l'historique. Il redécouvre aussi les mêmes faits et retombe dans les mêmes boucles d'échec.

## Ce que ça fait vraiment
Trois mécanismes : des « micro-skills » (faits du dépôt injectés au démarrage après trois confirmations), l'élagage des outils jamais utilisés via les réglages de l'agent, et un garde-fou qui redirige un tour bloqué (un juge, une seule relance par défaut). Les micro-skills sont désactivés par défaut. Les données restent dans `~/.tokeneconomizer`. Le README annonce 18,4 à 30,9 % de coût en moins sur SWE-Bench (mesure des auteurs).

## Comment c'est branché
Schéma simplifié d'après la fiche, sans diagramme fourni.
```mermaid
flowchart LR
  S["Sessions de l'agent"] --> L["~/.tokeneconomizer"]
  L --> M["Micro-skills"]
  L --> T["Tool pruning"]
  L --> G["Loop guard"]
  M --> A["Agent (Claude Code, Codex, Copilot CLI, Pi)"]
  T --> A
  G --> A
```

## Essayer
```bash
git clone https://github.com/microsoft/TokenEconomizer.git
claude plugin marketplace add "$PWD/TokenEconomizer"
claude plugin install tokeneconomizer@tokeneconomizer
```
Puis `/tokeneconomizer:status` dans `claude`.

## Coût et pièges
Pas de clé d'API propre, mais le juge et le proposeur de faits passent par ton agent, donc sur ton forfait. Python 3.10 ou plus dans le `PATH`. Le README fourni est tronqué : la suite (limites, hôtes) n'a pas été lue.

## Ce que ce n'est pas
Ce n'est pas un proxy ni un changement de modèle : l'agent reste intact. L'élagage ne marche pas sur tous les hôtes (non disponible sur Pi, Cursor, opencode, etc.). Les gains viennent après plusieurs sessions dans le même dépôt.

## Alternatives
Aucune alternative nommée dans le README fourni.

## Pour toi
À surveiller : l'idée est utile si tu paies un agent de code au quotidien, mais les chiffres sont ceux des auteurs et la mise en place demande de mesurer sur tes propres dépôts.

