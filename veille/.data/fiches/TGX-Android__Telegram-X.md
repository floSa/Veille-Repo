---
schema: 1
depot: TGX-Android/Telegram-X
source_readme_sha: 9bfd37eccbcd1c96
ecrite_le: 2026-12-22
nature: app
deploiement: compilation
prerequis: [clé d'API, service tiers, beaucoup de RAM]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: [licence copyleft, dépend d'un SaaS]
verdict: ignorer
---

# TGX-Android/Telegram-X

> **Client Telegram Android** alternatif et officiel, construit sur la bibliothèque TDLib.

## Le problème
Vouloir un client Telegram différent, au code vérifiable, avec des APK reproductibles.

## Ce que ça fait vraiment
Fournit le code complet de l'application : discussions, médias, appels, notifications, comptes et thèmes, au-dessus de TDLib et MTProto. Documente la reproduction des builds publics sous Ubuntu et la vérification d'un APK par empreinte SHA-256.

## Comment c'est branché
```mermaid
flowchart TD
  ACT["BaseActivity.java"] --> CHAT["MessagesController.java"]
  CHAT --> SEND["SendHelper.java"]
  SEND --> TD["Tdlib.java"]
  ACC["TdlibManager.java"] --> TD
  TD --> TG["Service Telegram"]
  PUSH["Notifications push"] --> ACT
```

## Essayer
```bash
git clone --recursive https://github.com/TGX-Android/Telegram-X tgx
./gradlew assembleLatestDebug
```

## Coût et pièges
Gratuit. JDK, 8 Go de RAM et plus de 7 Go de disque. Publier demande des identifiants d'API Telegram et une configuration Firebase.

## Ce que ce n'est pas
Ce n'est pas une bibliothèque de bots ni un client auto-hébergé : tout passe par les serveurs Telegram.

## Alternatives
Aucune nommée dans le README.

## Pour toi
Application mobile grand public, sans réutilisation pour la data ; pour un bot Telegram, ce n'est pas le bon point d'entrée.

