---
schema: 1
depot: Tyrrrz/DiscordChatExporter
source_readme_sha: dcc9a8718a333acb
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [compte à créer]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: []
verdict: surveiller
---

# Tyrrrz/DiscordChatExporter

> **Export des historiques Discord** en fichiers, par interface graphique ou ligne de commande.

## Le problème
Discord ne donne pas, à travers ce que décrit le projet, de fichier exploitable d'un salon à archiver ou analyser.

## Ce que ça fait vraiment
Se connecte avec un jeton utilisateur ou bot et exporte en HTML, TXT, CSV ou JSON.
Gère pièces jointes, intégrations, emojis et markdown.
Filtre par date ou message et découpe les fichiers.
Les exports sont autonomes et lisibles hors ligne.

## Comment c'est branché
```mermaid
flowchart TD
  CLI["Cli"] --> CMD["Commandes"]
  GUI["Gui Avalonia"] --> CMD
  CMD --> DC["DiscordClient"]
  DC --> API["API REST Discord"]
  CMD --> EX["MessageExporter"]
  EX --> W["Writers HTML JSON CSV"]
  W --> FS["Fichiers locaux"]
```

## Essayer
```bash
docker pull tyrrrz/discordchatexporter
brew install discordchatexporter
```

## Coût et pièges
Il faut un compte Discord et un jeton. Les paquets communautaires peuvent être en retard.
L'usage d'un jeton utilisateur est à vérifier au regard des conditions de Discord : le README extrait n'en parle pas.

## Ce que ce n'est pas
Pas un bot de modération ni une sauvegarde continue.
Exporter des messages de tiers pose une question de données personnelles.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À surveiller : le JSON peut nourrir un corpus ou un RAG sur un serveur dont tu as l'autorisation, pas au-delà.

