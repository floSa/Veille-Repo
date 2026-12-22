---
schema: 1
depot: nickheyer/discopanel
source_readme_sha: 10eb0f99371eafbb
ecrite_le: 2026-12-22
nature: service
deploiement: docker
prerequis: [Docker, beaucoup de RAM]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [mainteneur unique]
verdict: ignorer
---

# nickheyer/discopanel

> **Panneau web** pour gérer des serveurs Minecraft en conteneurs, avec proxy et modpacks.

## Le problème
Gérer plusieurs serveurs Minecraft, versions Java, ports et modpacks à la main est fastidieux.

## Ce que ça fait vraiment
Lance chaque serveur dans son conteneur, avec console en direct, RCON, limites mémoire et sauvegardes.
Route les joueurs par nom d'hôte via un proxy et installe des modpacks CurseForge.
Le front SvelteKit appelle une API RPC protobuf ; un hub WebSocket pousse logs et événements.

## Comment c'est branché
```mermaid
flowchart TD
  A["servers/[id]/+page.svelte"] --> B["lib/api/rpc-client.ts"]
  B --> E["internal/rpc/server.go"]
  E --> F["internal/rpc/services/server.go"]
  F --> H["internal/docker/client.go"]
  F --> I["internal/proxy/manager.go"]
  F --> J["internal/db/store.go"]
  A --> G["internal/ws/hub.go"]
```

## Essayer
```bash
git clone https://github.com/nickheyer/discopanel
cd discopanel
docker run --rm -v "$(pwd):/workspace" -w /workspace -u "$(id -u):$(id -g)" bufbuild/buf:latest generate
cd web/discopanel && npm install && npm run build && cd ../..
go build -o discopanel cmd/discopanel/main.go
./discopanel
```

## Coût et pièges
Le socket Docker est monté dans le conteneur, ce qui donne un contrôle étendu de l'hôte.
Authentification désactivée par défaut ; chemins de données identiques à l'hôte, droits 1000:1000.

## Ce que ce n'est pas
Pas un hébergeur : la machine reste la tienne.
Les binaires précompilés ne sont pas encore fournis.

## Alternatives
Aucune nommée dans le README.

## Pour toi
Ignorer : administration de serveurs de jeu ; seul le schéma Docker plus proxy peut servir d'inspiration.

