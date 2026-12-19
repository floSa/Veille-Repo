---
schema: 1
depot: ghorbelhamdi/buddy-android
source_readme_sha: 75159027178a1480
ecrite_le: 2026-12-19
nature: app
deploiement: binaire
prerequis: [compte à créer]
cout: freemium
maturite: expérimental
gouvernance: une personne
alertes: [mainteneur unique, dépend d'un SaaS]
verdict: surveiller
---

# ghorbelhamdi/buddy-android

> Bulle de chat Android qui laisse Claude Code, Codex, OpenCode ou d'autres agents utiliser ton téléphone.

## Le problème
Les agents de code ne peuvent pas agir dans les applications de ton téléphone sans PC, adb ni root.

## Ce que ça fait vraiment
Application Android avec service d'accessibilité. L'agent tourne dans un petit Linux (Alpine via proot) dans l'app, et pilote l'écran via un serveur MCP local : lire, toucher, saisir. Demande confirmation avant envoi, achat ou suppression. Mode arrière-plan, équipes d'agents, modèles locaux (Gemma, Qwen).

## Comment c'est branché
Mermaid d'après le schéma du README, simplifié.

```mermaid
flowchart LR
    B["App Buddy"] --> L["Linux Alpine proot"]
    L --> G["claude codex opencode pi"]
    G --> M["MCP 127.0.0.1"]
    M --> S["Service d'accessibilité"]
    S --> P["Applis du téléphone"]
```

## Essayer
```bash
git clone --recurse-submodules https://github.com/ghorbelhamdi/buddy-android.git
./gradlew assembleRelease
./build.sh
```

## Coût et pièges
Buddy est gratuit ; l'agent consomme ton abonnement (Claude, ChatGPT, Google, GitHub) ou les modèles gratuits d'OpenCode. Android 11 minimum, 64 bits. Google Play a refusé l'app ; installation par APK ou F-Droid.

## Ce que ce n'est pas
Pas pour iPhone. Les petits modèles locaux échouent sur les tâches longues. Le risque principal est l'injection de prompt via les messages ou pages.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À surveiller : démonstration concrète d'agents sur mobile via MCP, mais le service d'accessibilité est un risque réel de sécurité.

