---
schema: 1
depot: ResistanceTo/MiniWatts
source_readme_sha: a515097b8ddfbbb6
ecrite_le: 2026-12-22
nature: app
deploiement: autre
prerequis: [compte à créer]
cout: gratuit
maturite: expérimental
gouvernance: une personne
alertes: [mainteneur unique]
verdict: ignorer
---

# ResistanceTo/MiniWatts

> **Moniteur de batterie et de charge pour iPhone et iPad, via des API privées.**

## Le problème
iOS ne montre ni la puissance réellement reçue ni les températures pendant la charge.
La puissance annoncée d'un chargeur n'est qu'un plafond.

## Ce que ça fait vraiment
Lit les capteurs d'alimentation et thermiques : puissance d'entrée, part arrivant à la batterie, pertes en chaleur.
Historise les sessions, avec widget, activité en direct et compteur flottant.
Aucun code réseau.

## Comment c'est branché
```mermaid
flowchart TD
  IOK["IOKitBattery.swift"] --> PM["PowerMonitor.swift"]
  HID["HIDSensors.swift"] --> PM
  THM["ThermalMonitor.swift"] --> PM
  PM --> MOD["Model - PowerSnapshot"]
  MOD --> ROOT["RootView.swift"]
  MOD --> PUB["WidgetPublisher.swift"]
  PUB --> WGT["BatteryWidget.swift"]
```

## Essayer
```bash
./scripts/build-ipa.sh
TEAM_ID=ABCDE12345 ./scripts/build-ipa.sh signed
```

## Coût et pièges
Installation hors App Store, à signer avec un identifiant Apple ; en compte gratuit, expiration après sept jours.
Vérifié sur un iPhone Air seulement : d'autres modèles peuvent afficher des valeurs fausses.

## Ce que ce n'est pas
Pas un outil de santé de batterie : santé et cycles sont filtrés par iOS.
Pas un wattmètre mural.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer : gadget de diagnostic iOS, sans usage data ou IA.

