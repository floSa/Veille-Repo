---
schema: 1
depot: harmont-dev/hyper
source_readme_sha: 5731a2d82c9fe2b5
ecrite_le: 2026-12-19
nature: outil
deploiement: compilation
prerequis: [service tiers]
cout: gratuit
maturite: expérimental
gouvernance: entreprise
alertes: []
verdict: surveiller
---

# harmont-dev/hyper

> Orchestrateur distribué de microVM Firecracker en Elixir, avec disques à copie sur écriture.

## Le problème
Les bacs à sable cloud pour agents sont chers, limités ou peu fiables, et peu proposent un fork de disque rapide en open source.

## Ce que ça fait vraiment
Démarre des microVM Firecracker à partir d'images OCI, avec un système de fichiers en copie sur écriture. Les nœuds rejoignent le cluster et deviennent exécuteurs. L'ordonnancement privilégie les nœuds qui partagent le plus de ressources. Il expose une API Elixir et une API gRPC.

## Comment c'est branché
```mermaid
flowchart TD
    A["Application Elixir ou gRPC"] --> B["Hyper : orchestrateur"]
    B --> C["Nœud 1 : Firecracker"]
    B --> D["Nœud 2 : Firecracker"]
    B --> E["PostgreSQL"]
    C --> F["Disque COW superposé"]
```
Schéma simplifié d'après la fiche, sans diagramme fourni.

## Essayer
```sh
git clone https://github.com/harmont-dev/hyper && cd hyper
./setup.sh
iex -S mix
```

## Coût et pièges
Demande Ubuntu ou Debian avec KVM (métal nu ou virtualisation imbriquée), Elixir et une base Postgres. L'API gRPC n'est pas authentifiée et désactivée par défaut. Le statut est « précoce », sans support ni SLA.

## Ce que ce n'est pas
Pas de snapshot de la mémoire vive (non prévu). Pas un service géré : tu opères toi-même. Produit conçu surtout pour harmont.dev.

## Alternatives
Daytona : meilleur support. Freestyle.sh : plus rapide, surtout pour le fork de RAM. Runloop : cité mais jugé limité par l'auteur.

## Pour toi
À surveiller : utile si tu fais tourner des agents dans des bacs à sable auto-hébergés, mais le projet est jeune et sans support.

