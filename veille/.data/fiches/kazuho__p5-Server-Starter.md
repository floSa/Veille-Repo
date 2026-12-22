---
schema: 1
depot: kazuho/p5-Server-Starter
source_readme_sha: 19afd370bfb8b10f
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: [licence à vérifier, dernier commit ancien]
verdict: ignorer
---

# kazuho/p5-Server-Starter

> **Superdémon Perl** qui redémarre un serveur sans couper les connexions, pour administrateurs.

## Le problème
Redémarrer un serveur coupe le port d'écoute et les requêtes en cours.

## Ce que ça fait vraiment
`start_server` ouvre les ports TCP ou sockets Unix et passe les descripteurs au serveur lancé.
Sur SIGHUP, il démarre une nouvelle instance et n'arrête l'ancienne qu'en cas de succès.
Le serveur doit gérer SIGTERM proprement.

## Comment c'est branché
```mermaid
flowchart TD
  SS["script/start_server"] --> ST["lib/Server/Starter.pm"]
  ST --> GD["Starter/Guard.pm"]
  ST --> SRV["Serveur applicatif"]
  T1["t/01-starter.t"] --> SS
  BP["Build.PL"] --> ST
```

## Essayer
```bash
start_server --port=80 my_httpd
```

## Coût et pièges
Nécessite Perl. Le serveur lancé doit lire les descripteurs depuis une variable d'environnement.

## Ce que ce n'est pas
Pas un gestionnaire de processus complet ni un serveur web.
Dernier push en 2023.

## Alternatives
- Net::Server::SS::PreFork : personnalité Net::Server compatible, citée par le README.

## Pour toi
À ignorer sauf legacy Perl : tes services Python passent plutôt par leur orchestrateur pour les redémarrages.

