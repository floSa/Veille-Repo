# Tyrrrz/DiscordChatExporter

> **Export of Discord histories** to files, via graphical interface or command line.

## The problem
From what the project describes, Discord does not provide a usable file of a channel to archive or analyse.

## What it actually does
Logs in with a user or bot token and exports to HTML, TXT, CSV or JSON.
Handles attachments, embeds, emojis and markdown.
Filters by date or message and splits files.
Exports are self-contained and readable offline.

## How it is wired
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

## Trying it
```bash
docker pull tyrrrz/discordchatexporter
brew install discordchatexporter
```

## Cost and gotchas
You need a Discord account and a token. Community packages may lag behind.
Using a user token should be checked against Discord's terms: the README excerpt does not mention it.

## What it is not
Not a moderation bot nor a continuous backup.
Exporting other people's messages raises a personal data question.

## Alternatives
No alternative named in the README.

## For you
Worth watching: the JSON can feed a corpus or a RAG on a server you have permission for, not beyond.
