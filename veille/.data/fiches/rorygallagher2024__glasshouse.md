---
schema: 1
depot: rorygallagher2024/glasshouse
source_readme_sha: eeb2d0a27efcf081
ecrite_le: 2026-12-19
nature: app
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [mainteneur unique]
verdict: ignorer
---

# rorygallagher2024/glasshouse

> Serveur local pour téléviseurs LG webOS rootés : tableau de bord, vie privée et domotique.

## Le problème
Les TV connectées imposent publicité, télémétrie et services du constructeur, sans contrôle local.

## Ce que ça fait vraiment
Tourne directement sur la TV rootée et sert un tableau de bord web. Bloque pubs et traqueurs, remplace l'écran d'accueil, offre une télécommande, des économiseurs d'écran, un suivi OLED et un pont MQTT pour Home Assistant. Appli Android associée.

## Comment c'est branché
Schéma simplifié d'après la fiche, sans diagramme fourni.
```mermaid
flowchart LR
  A["TV rootée (Homebrew Channel)"] --> B["Serveur Glasshouse"]
  B --> C["Dashboard web :8080"]
  B --> D["Pont MQTT"]
  D --> E["Home Assistant"]
  B --> F["App Android"]
```

## Essayer
```bash
# 1. Rooter la TV et installer le Homebrew Channel
# 2. Cloner le dépôt, puis depuis server/ :
./deploy.sh <ip-de-la-tv>
# 3. Ouvrir http://<ip-de-la-tv>:8080/
```

## Coût et pièges
Gratuit. Il faut rooter la TV (risque de brick, garantie perdue, aucune responsabilité de l'auteur). Le tableau de bord n'a pas d'authentification par défaut : ne jamais exposer le port 8080 sur Internet.

## Ce que ce n'est pas
Pas un outil officiel LG. Ne sert à rien sans TV rootée.

## Alternatives
Aucune alternative nommée dans le README (Pane est cité comme télécommande communautaire, pas comme concurrent).

## Pour toi
À ignorer : projet domotique sans lien avec data, IA ou MLOps ; ne vaut la peine que si tu as une TV LG et un Home Assistant.

