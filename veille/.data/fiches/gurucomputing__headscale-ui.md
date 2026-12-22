---
schema: 1
depot: gurucomputing/headscale-ui
source_readme_sha: c2160b2096cbd298
ecrite_le: 2026-12-22
nature: app
deploiement: docker
prerequis: [Docker, service tiers]
cout: gratuit
maturite: utilisable
gouvernance: entreprise
alertes: []
verdict: ignorer
---

# gurucomputing/headscale-ui

> **Interface web** pour administrer un serveur Headscale, l'alternative auto-hébergée à la coordination Tailscale.

## Le problème
Headscale se pilote en ligne de commande, ce qui rend la gestion des appareils et utilisateurs malcommode.

## Ce que ça fait vraiment
Site statique Svelte servi sous `/web`, qui appelle l'API de Headscale avec une clé d'API.
Gère appareils, utilisateurs et réglages.
Disponible en image Docker sur les ports 8080 et 8443, avec certificat auto-signé.

## Comment c'est branché
```mermaid
flowchart TD
  BR["Navigateur"] -->|"/web"| PX["Proxy inverse Caddy ou Traefik"]
  PX --> UI["Conteneur headscale-ui"]
  PX -->|"API"| HS["Serveur headscale"]
  CFG["config.yaml"] --> HS
  GA["GitHub Actions"] --> REG["ghcr.io"]
  REG --> UI
```

## Essayer
Le README donne un `docker-compose` avec les images `headscale/headscale:stable` et `ghcr.io/gurucomputing/headscale-ui:latest`. Puis, pour la clé :
```bash
headscale apikeys create
```

## Coût et pièges
Proxy inverse obligatoire : même sous-domaine que Headscale, sinon régler CORS. Les IP et ports bruts ne marchent pas.
Vérifier la table de correspondance des versions et le changement de ports par défaut.

## Ce que ce n'est pas
Ce n'est pas un serveur VPN : sans Headscale, l'interface ne sert à rien.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer, sauf si tu gères déjà un réseau Headscale pour tes machines de calcul.

