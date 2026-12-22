---
schema: 1
depot: VirusTotal/vt-cli
source_readme_sha: ba9120dccd273d40
ecrite_le: 2026-12-22
nature: outil
deploiement: binaire
prerequis: [clé d'API, compte à créer]
cout: freemium
maturite: éprouvé
gouvernance: entreprise
alertes: [dépend d'un SaaS]
verdict: surveiller
---

# VirusTotal/vt-cli

> **Client en ligne de commande** de VirusTotal, pour analystes et automatisation de vérifications.

## Le problème
Vérifier des fichiers, URL ou domaines un par un dans le navigateur ne s'automatise pas.

## Ce que ça fait vraiment
Interroge les fiches de fichiers, URL, domaines et IP, lance des scans, des recherches et des Retrohunt, gère les règles YARA LiveHunt. Sortie YAML, JSON ou CSV, avec filtrage des champs par `--include` et `--exclude`.

## Comment c'est branché
```mermaid
flowchart TD
  M["vt/main.go"] --> R["cmd/vt.go"]
  R --> F["cmd/file.go"]
  R --> S["cmd/search.go"]
  F --> C["utils/client.go"]
  S --> C
  C --> P["utils/printer.go"]
  P --> Y["yaml/yaml.go"]
  P --> CSV["csv/csv.go"]
```

## Essayer
```sh
git clone https://github.com/VirusTotal/vt-cli
cd vt-cli
make install
vt init
vt url http://www.virustotal.com --include=reputation,total_votes.*
```

## Coût et pièges
Clé gratuite limitée en requêtes par minute ; recherches et téléchargements sont payants. Les fichiers soumis partent chez VirusTotal : ne pas y envoyer de données sensibles. La clé est enregistrée dans `~/.vt.toml`.

## Ce que ce n'est pas
Pas un antivirus local : tout passe par l'API du service. Les formules brew, winget et Chocolatey ne sont pas maintenues par VirusTotal.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
Surveiller : pratique pour contrôler des artefacts téléchargés dans un pipeline, à condition d'accepter l'envoi à un tiers et le quota.

