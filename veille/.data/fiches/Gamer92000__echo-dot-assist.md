---
schema: 1
depot: Gamer92000/echo-dot-assist
source_readme_sha: 02acfbdafe2537e6
ecrite_le: 2026-12-19
nature: outil
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: expérimental
gouvernance: une personne
alertes: [mainteneur unique]
verdict: ignorer
---

# Gamer92000/echo-dot-assist

> Remplace Alexa sur un vieil Echo par un satellite vocal Home Assistant qui ne parle jamais à Amazon.

## Le problème
Un vieil Echo dépend du cloud d'Amazon pour toute commande vocale.

## Ce que ça fait vraiment
Conserve le traitement micro et le mot d'éveil d'Amazon. Installe `hassmic`, un démon que Home Assistant découvre comme appareil ESPHome, sans YAML ni add-on. Pare-feu contre Amazon, mises à jour signées, page de réglages sur le port 28931, mode Wyoming possible.

## Comment c'est branché
Schéma simplifié d'après la fiche, sans diagramme fourni.
```mermaid
flowchart LR
  A["Echo (micro + wake word)"] --> B["hassmic"]
  B --> C["Home Assistant Assist"]
  B --> D["Music Assistant"]
  E["scripts/setup.sh"] --> B
```

## Essayer
```bash
scripts/setup.sh
scripts/ota-push.sh <adresse>
scripts/install-system.sh --uninstall
```

## Coût et pièges
Il faut un PC Linux physique (pas de VM ni WSL), adb, fastboot et un accès USB, parfois de la soudure. L'installation déverrouille le bootloader et peut briquer l'Echo. Home Assistant 2026.8 ou plus récent. Le README dit lui-même : code écrit par IA, non audité.

## Ce que ce n'est pas
Pas une application logicielle seule : c'est une modification matérielle et système. Ne fonctionne que sur les modèles d'Echo pris en charge.

## Alternatives
Aucune alternative nommée dans le README (il cite gamer-firebreak comme source de déverrouillage).

## Pour toi
À ignorer : bricolage matériel risqué, sans rapport avec data ou MLOps, sauf si tu pilotes déjà une maison avec Home Assistant.

