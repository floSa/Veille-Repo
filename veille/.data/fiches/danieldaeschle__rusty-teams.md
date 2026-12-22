---
schema: 1
depot: danieldaeschle/rusty-teams
source_readme_sha: 472a029a2eacbc48
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [compte à créer]
cout: gratuit
maturite: expérimental
gouvernance: une personne
alertes: [dépend d'un SaaS, mainteneur unique]
verdict: surveiller
---

# danieldaeschle/rusty-teams

> **Client Microsoft Teams natif et non officiel, écrit en Rust, pour Windows, Linux, macOS.**

## Le problème
Le client officiel est lourd et peu adapté à certains environnements Linux.

## Ce que ça fait vraiment
Il se connecte via une page Teams cachée et réutilise ses jetons pour appeler Graph et le service de chat.
Il garde un cache SQLite avec recherche plein texte hors ligne.
Un serveur MCP local, désactivé par défaut, laisse un agent lire des conversations et proposer des réponses que tu envoies toi-même.
Les appels sont annoncés comme encore instables.

## Comment c'est branché
```mermaid
flowchart TD
  AP["crates/app"] --> STA["crates/app-state"]
  STA --> CH["crates/chatsvc"]
  STA --> CA["crates/calling"]
  CH --> CO["crates/core"]
  CA --> CO
  CO --> MS["Services web de Teams"]
```

## Essayer
```bash
curl -fsSL https://rusty-teams.app/install.sh | sh
```

## Coût et pièges
Un compte Microsoft Teams est nécessaire ; sur macOS l'app n'est pas notarisée.
La session de connexion est conservée sur disque, à vérifier avec la politique de sécurité de ton entreprise.

## Ce que ce n'est pas
Ni affilié à Microsoft ni garanti : les API web utilisées peuvent changer à tout moment. Pour un appel important, garder le client officiel.

## Alternatives
Aucun autre dépôt nommé ; le README cite Teams web et l'application officielle en repli.

## Pour toi
À surveiller pour son serveur MCP prudent (lecture et brouillons), mais trop jeune pour ton poste professionnel.

