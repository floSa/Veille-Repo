---
schema: 1
depot: joewongjc/type4me
source_readme_sha: 16eba4299136e118
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [clé d'API, service tiers]
cout: clé d'API à ta charge
maturite: utilisable
gouvernance: une personne
alertes: [mainteneur unique]
verdict: surveiller
---

# joewongjc/type4me

> **Dictée vocale** pour macOS avec traitement par LLM, historique et modes personnalisables.

## Le problème
Les outils de dictée par IA sont chers, fermés ou peu configurables.

## Ce que ça fait vraiment
Un raccourci enregistre, transcrit (15 fournisseurs cloud ou SenseVoice et Qwen3-ASR en local) puis insère le texte.
Huit modes : brut, contextuel, traduction, questions, actions Mac, polissage, invite, délégation.
Vocabulaire, historique des coûts et sauvegardes locales ; scheme URL pour l'automatisation.

## Comment c'est branché
```mermaid
flowchart TD
  H["HotkeyManager"] --> A["AudioCaptureEngine"]
  A --> S["RecognitionSession"]
  S --> ASR["ASRProvider"]
  S --> L["LLMClient"]
  S --> I["TextInjectionEngine"]
  S --> DB["HistoryStore"]
```

## Essayer
```bash
open 'type4me://settings'
open -g 'type4me://toggle'
```
Installation par DMG depuis les téléchargements.

## Coût et pièges
Clés vocales et LLM à ta charge ; le local exige Apple Silicon et environ 8 Go. L'app n'est pas certifiée Apple et le README propose de désactiver Gatekeeper (`spctl --master-disable`) : à éviter.

## Ce que ce n'est pas
Pas un agent capable de tout piloter sur le Mac. La précision de 100 % promise par l'auteur n'est pas démontrée. macOS 14 minimum.

## Alternatives
Aucun dépôt alternatif nommé dans le README.

## Pour toi
Intéressant si tu dictes des invites sur Mac ; lire les consignes de sécurité et préférer compiler ou retirer la seule quarantaine.

