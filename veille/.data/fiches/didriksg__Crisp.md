---
schema: 1
depot: didriksg/Crisp
source_readme_sha: fefc29a27b7fa0ad
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [mainteneur unique]
verdict: surveiller
---

# didriksg/Crisp

> **Application macOS** de contrôle des écrans externes (netteté, luminosité, préréglages), pour utilisateurs Mac.

## Le problème
macOS affiche flou ou trop petit certains écrans externes et ne règle pas leur luminosité.

## Ce que ça fait vraiment
Mise à l'échelle HiDPI, luminosité et volume par DDC, préréglages, disposition et écrans virtuels.
Pilotage par Raccourcis et par `crispctl`, dont la sortie JSON convient aux scripts.
Une compétence peut être installée pour Claude Code ou Codex.

## Comment c'est branché
```mermaid
flowchart TD
  CLI["crispctl main.swift"] --> SRV["CrispControlServer.swift"]
  SRV --> MGR["DisplayManager.swift"]
  PANEL["MenuBarView.swift"] --> MGR
  MGR --> BR["BrightnessService.swift"]
  BR --> DDC["DDCService.swift"]
  PRE["PresetService.swift"] --> BR
```

## Essayer
```bash
brew install --cask crisp
crispctl display list
crispctl brightness set <display> 40
crispctl preset apply Night
```

## Coût et pièges
Gratuit, MIT, macOS 14 minimum. Mot de passe admin une fois par écran pour la mise à l'échelle fine.
Accessibilité requise pour les touches de luminosité ; DDC dépend du moniteur.

## Ce que ce n'est pas
Pas aussi complet que BetterDisplay ou Lunar, comme le reconnaît le README.
Pas disponible hors macOS.

## Alternatives
- BetterDisplay : plus profond, pour des réglages avancés.
- Lunar : de même, orienté luminosité.
- MonitorControl : cité dans la comparaison, pour un besoin plus simple.

## Pour toi
À surveiller si tu travailles sur Mac avec écran externe flou ; hors ce cas, rien pour la data.

