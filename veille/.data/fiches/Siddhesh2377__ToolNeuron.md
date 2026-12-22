---
schema: 1
depot: Siddhesh2377/ToolNeuron
source_readme_sha: 7c78530e27e6d1f3
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [beaucoup de RAM]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [mainteneur unique]
verdict: surveiller
---

# Siddhesh2377/ToolNeuron

> **Assistant IA Android** entièrement sur l'appareil : chat, RAG, voix et serveur local.

## Le problème
Utiliser un assistant sur mobile envoie d'habitude conversations et documents vers un cloud.

## Ce que ça fait vraiment
Exécute des modèles GGUF avec métriques de débit, vision par `mmproj`, RAG sur PDF et bureautique, voix via sherpa-onnx.
Expose un serveur HTTP compatible OpenAI avec jeton, et charge des plugins en bac à sable.

## Comment c'est branché
```mermaid
flowchart TD
  APP["app"] --> PEXC["plugin-exc"]
  PEXC --> PAPI["plugin-api"]
  APP --> NSRV["native-server"]
  APP --> HXS["hxs"]
  HXS --> HENC["hxs_encryptor"]
  APP --> LIBS["libs aar IA"]
```

## Essayer
```bash
./gradlew :app:compileDebugKotlin
./gradlew :app:installDebug
./gradlew :app:assembleRelease
```

## Coût et pièges
Gratuit ; Android avec `minSdk 31`, JDK 17 pour compiler. Les modèles pèsent sur la mémoire. Dix échecs de PIN effacent les données.

## Ce que ce n'est pas
Pas d'appel d'outils ni de cloud : retirés du périmètre.
La sécurité décrite n'est pas présentée comme auditée par un tiers.

## Alternatives
- Aucune citée dans le README.

## Pour toi
À surveiller : bon exemple d'inférence et de RAG embarqués avec API locale, mais porté par une seule personne.

