---
schema: 1
depot: CariusLars/ar_flutter_plugin
source_readme_sha: b95672f04d353cd0
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [service tiers]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [dernier commit ancien, mainteneur unique]
verdict: ignorer
---

# CariusLars/ar_flutter_plugin

> **Plugin Flutter** de réalité augmentée collaborative, sur ARCore et ARKit, pour développeurs mobiles.

## Le problème
Gérer la réalité augmentée séparément sur iOS et Android double le travail.

## Ce que ça fait vraiment
Expose une vue Flutter avec gestionnaires de session, d'objets et d'ancres.
Place des modèles GLTF ou GLB sur des plans, avec gestes et captures d'écran.
Les ancres cloud partagent les objets entre appareils via Google Cloud Anchor et Firebase.

## Comment c'est branché
```mermaid
flowchart TD
  B["lib/widgets/ar_view.dart"] --> C["ar_session_manager.dart"]
  B --> D["ar_object_manager.dart"]
  B --> E["ar_anchor_manager.dart"]
  C --> F["ArFlutterPlugin.kt"]
  F --> G["AndroidARView.kt"]
  C --> I["SwiftArFlutterPlugin.swift"]
  E --> H["CloudAnchorHandler.kt"]
```

## Essayer
```bash
flutter pub add ar_flutter_plugin
```

## Coût et pièges
Flutter et appareil compatible ARCore ou ARKit ; permissions iOS à ajouter au Podfile.
Les ancres cloud demandent une configuration Google et Firebase. Environ 123 tickets ouverts, dernier push en 2024.

## Ce que ce n'est pas
Pas un moteur 3D complet ni un projet activement suivi.

## Alternatives
- arkit_flutter_plugin : base iOS seule.
- arcore_flutter_plugin : base Android seule.

## Pour toi
Ignorer : réalité augmentée mobile à l'arrêt, sans lien avec la data ou le MLOps.

